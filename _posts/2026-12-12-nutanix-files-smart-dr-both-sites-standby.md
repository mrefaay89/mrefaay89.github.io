---
layout: post
title: "When Both Sides of Nutanix Files Smart DR Say Standby"
date: 2026-12-12
categories: hybrid-infrastructure nutanix storage
---

![When both sides of Nutanix Files Smart DR say standby](/assets/images/smartdr_header.png)

Smart DR is supposed to have exactly one active side. The primary file server takes writes, the recovery file server holds a read-only copy, and a failover swaps the two. This post is about the morning when Prism Central showed both file servers as standby. Nobody could write to the protected shares. The protection policies had disappeared from Prism Central. And every action that might have fixed it from the UI was refused.

It happened after a routine-looking change on a production deployment: the primary file server was moved to a new cluster. What follows is how we worked out where the lock actually was, why only one side could be opened, the workaround that brought users back while Nutanix Support was on the call, and what we'd do differently. Names, UUIDs and sizes are changed. The commands, outputs and decisions are the real ones.

| Written against | Version |
|---|---|
| Nutanix Files | Files Manager and Files Storage 5.4 guides |
| Where it happened | A production deployment on Files 5.2 or later, two file servers in a Smart DR relationship |
| Where you run the commands | An FSVM of the file server, as `nutanix` |

**Before anything else:** the investigation commands in this post only read. The one command that changes something, `zfs set readonly=off`, was run with Nutanix Support on the call, on one side only, as a workaround. Don't run it on your own. If your file servers are in this state, open a Severity 1 case first and use this post to understand what Support is looking at.

## How Smart DR Is Supposed to Look

Smart DR replicates shares, not whole file servers. A protection policy names the primary file server, the recovery file server, the shares and the replication frequency, and different shares can have different policies. Under a policy, the Files Manager guide describes three states for the pair of file servers:

| State | Primary file server | Recovery file server | When you see it |
|---|---|---|---|
| Active-Standby | Read-write | Read-only | Normal operation. Replication runs from primary to recovery |
| Standby-Active | Read-only | Read-write | After a planned failover. Replication runs from recovery to primary |
| Active-Active | Read-write | Read-write | After an unplanned failover. Replication has stopped until you resume it and choose a direction |

There is no fourth state in the guide. Every Smart DR operation, from failover and failback to resume replication and switch direction, starts from one of these three and ends in another.

![Smart DR states](/assets/images/smartdr_states.png)

*Figure 1: The three Smart DR states in the Files Manager guide, and the fourth one we found.*
{: style="text-align: center;"}

Two more details from the guide matter here:

- When both Prism Central instances are paired as availability zones, policy operations happen on the Prism Central where the policy was created, and Smart DR operations such as failover happen on the recovery site's Prism Central.
- **Resume replication** after an Active-Active state asks you to pick the side to keep active. The guide warns that this can cause data loss on the side that ends up as standby, because both sides may have unique writes. Remember this warning. It is the whole reason you never open both sides by hand.

## What Happened

The primary file server, which we'll call FS-PRIMARY, replicated a set of shares to FS-RECOVERY on another cluster. Both were visible in Files Manager with their policies, and the pair was in Active-Standby.

FS-PRIMARY then had to move to a new cluster. Files creates a protection domain for each file server when the file server is created (named `NTNX-<file server name>` by default, unless that option is cleared), so the move was done the classic way: replicate the protection domain to the new cluster, then migrate and activate it there. The FSVMs came up on the new cluster, and the file server was running.

Then the symptoms started:

1. The Smart DR policies and protected-share details were gone from Prism Central.
2. Users couldn't work on the protected shares: writes failed.
3. Trying to enable the protection policy again failed with:

```text
Enable protection policy task failed on file server FS-PRIMARY.
Enabling a policy on a standby site is not allowed: 87
```

4. Prism Central showed **both** file servers as standby.

The error message was the first real clue. Files Manager refused to touch FS-PRIMARY because, as far as the file server itself was concerned, FS-PRIMARY was a standby site. The recovery side was a standby site too. So there was no active side at all, and Files Manager had no policy left to fail over or resume. Nothing in the UI could change that.

The Files Storage guide describes protection domain-based DR for a file server and points to Files Manager for Smart DR, but it doesn't describe moving a file server that has Smart DR policies by migrating its protection domain. In our case, Support's final answer was that the relationship couldn't be repaired in place (more on that later). Treat that combination as a change to plan with Support, not one to run on your own.

## Finding Where the Lock Is

"Read-only" can come from several layers, and each layer has its own check. Work from the top down, and don't change anything until you know which layer is holding the share.

![Where the lock can live](/assets/images/smartdr_layers.png)

*Figure 2: The layers that can make a share read-only. Each has its own check.*
{: style="text-align: center;"}

### 1. Prism Central

In Files Manager, under **Data Replication**, check the policies and the state of each file server. In our case the policies were missing and both file servers showed standby. That told us *what* had happened, but not where the lock was enforced.

### 2. The share state on the file server

On any FSVM of the file server, `afs share.list` prints one block per share. When Smart DR holds a share read-only, its block ends with a `Share blocking` line. Trimmed, a block looks like this:

```text
Share name: Projects
Share UUID: 6c41...e2a1
...
Files-at-root: DISABLED
Status type: Available
Share blocking: Read-only (Smart DR)
```

The blocks are separated by a blank line, and `Share blocking` is the **last** line of a block. That makes the obvious `grep` misleading. This looks reasonable:

```bash
afs share.list | grep -B2 "Share name: Projects"
```

But the two lines *before* "Share name: Projects" belong to the end of the **previous** share's block. We read another share's `Read-only (Smart DR)` as belonging to the share we cared about, and lost time on it. Print one share's block on its own instead. `awk` in paragraph mode treats each blank-line-separated block as one record:

```bash
afs share.list | awk -v RS= '/: Projects\n/'
```

To see every share and its blocking state on one screen:

```bash
afs share.list | grep -i -E "Share name|Share UUID|Share blocking"
```

Note the share UUIDs here. You'll need them for the next layer.

### 3. The ZFS dataset behind the share

A Files share is stored on ZFS datasets inside the FSVMs, and a distributed share has datasets on several FSVMs. Each dataset has a `readonly` property. On our file servers, the standby copies of shares under healthy policies showed `on`, which is what you'd expect. The problem was that it was `on` for the protected shares on **both** file servers.

To check one share on every FSVM, run this from one FSVM. `allssh` runs the command on all FSVMs of the file server:

```bash
allssh "for z in \$(df -k | grep <share-uuid> | awk '{print \$1}'); do echo \$z \$(sudo zfs get -Hp -o value readonly \$z); done"
```

Each line is a dataset and its `readonly` value. Three traps we hit:

- **Grep by the share UUID, not by the volume group set.** The dataset names also contain a volume group set UUID, and on our file server one set was shared by many shares. Grepping by it returned datasets of every share on that set, including others that were correctly read-only.
- **The pool's root dataset isn't the share.** The root dataset of each pool, the name without a `/` part, can show `on` without blocking anything. Look at the share's own datasets.
- **Quote the whole `allssh` command.** Without the quotes, `df` runs on every FSVM, but `grep` and `awk` run once on the combined output. That's actually useful for a total (below), but it's not what you want when you need the value per FSVM.

To check the dataset under one specific folder, and prove whether the filesystem accepts writes:

```bash
P=/path/to/the/folder/on/the/fsvm
sudo zfs get -Hp -o name,value readonly $(df $P | tail -1 | awk '{print $1}')
sudo touch "$P/.write_test" && echo WRITE_OK && sudo rm "$P/.write_test"
```

The second line creates an empty file and removes it at once.

### 4. The SMB layer

If Smart DR shows no blocking and ZFS shows `readonly` off, but clients still get "Access Denied", look at the share's SMB settings. One we tripped over was in the same `afs share.list` block: `Files-at-root : DISABLED`. As the name says, users can't create files in the root of that share, only inside its top-level folders. Our first write test was at the root, so it failed even after the share was open. Always test inside a top-level folder.

### 5. The client

Finally the client. Drop old SMB sessions, which may still hold the read-only state from before, then reconnect by name:

```text
net use * /delete /y
```

Then check the user's **Effective Access** on the folder: Properties, Security, Advanced, Effective Access. If write and create are allowed there but the write still fails, the block is on the file server side, not in the ACL.

## Which Side Do You Open?

At this point we knew the lock was the ZFS `readonly` property on the protected shares' datasets, on both file servers. Both sides were also holding real data. The used space on each side was in the same range:

```bash
allssh df -k | grep <share-uuid> | awk '{s+=$3} END {printf "%.2f GB used\n", s/1024/1024}'
```

(Unquoted on purpose: this sums the share's used space across every FSVM.)

It's tempting to see two similar numbers and conclude that either side would do. They aren't equivalent:

- **FS-PRIMARY was the last writer.** Until the move, users wrote there, and replication ran *from* it. Every change up to the moment the shares locked is on FS-PRIMARY.
- **FS-RECOVERY is a copy as of the last completed replication.** Anything written on FS-PRIMARY after that is missing. Used space can't show this: a file modified in place doesn't change the total, and deletions and additions can cancel out.
- **Opening both is a split brain.** Users and applications would write to two copies. This is an Active-Active state that Files Manager didn't create and doesn't know about. When the relationship is rebuilt, one side's changes are lost, the same way the guide warns for resume replication.

So the rule is simple: **open exactly one side, the side that was active before the change**, and leave the other side read-only, untouched, as the last good copy.

![Open only the original primary](/assets/images/smartdr_which_side.png)

*Figure 3: Open the side that was active before the change. Never both.*
{: style="text-align: center;"}

If the goal had been to move users to the recovery side, that's a failover, and it needs Smart DR's own failover with a final replication, done through Files Manager or Support. Clearing `readonly` on the recovery side is not a failover.

## The Workaround That Brought Users Back

With Nutanix Support on the call, we cleared the `readonly` property on the protected shares' datasets on **FS-PRIMARY only**, on every FSVM that held a dataset of those shares:

```bash
sudo zfs set readonly=off <dataset>
```

Then we checked again with the per-FSVM loop above. Every dataset of those shares on FS-PRIMARY now read `off`, and users could write. FS-RECOVERY stayed exactly as it was.

Be clear about what this is:

- **It restores access. It doesn't repair Smart DR.** The policies are still gone, and the file servers still don't agree on a relationship. There is no DR for those shares until the relationship is rebuilt.
- **It can be undone by the system.** Until Support confirms otherwise, assume Smart DR could set the property back. Recheck the values after any Files operation, and keep the case open.
- **Write down what you changed** in the case, with the share UUIDs and datasets, so the engineer who rebuilds the relationship knows the state of each side.

## How It Ended

Support's conclusion was that the old Smart DR relationship couldn't be restored in place. The fix was a cleanup of the old Smart DR configuration followed by new protection policies from FS-PRIMARY to FS-RECOVERY. A new relationship means a **full replication**, not an incremental one from the old baseline.

For shares with tens of terabytes and many millions of files, that's a project in itself. It needs time for the full copy, network capacity between the sites, and a period with no DR coverage that the business has to accept. Plan for it the moment Support mentions a cleanup.

## What We'd Do Differently

- **Treat a Smart DR-protected file server as part of a pair.** Before moving either file server to another cluster, by protection domain or any other way, open a case and agree the method with Support. Ask whether the policies will survive, and what happens to the state on each side.
- **Use the operations Smart DR knows about** for anything that changes which side is active: planned failover, failback and switch direction. They move the pair between the documented states.
- **Write down the pair before any change**: which file server is primary for which shares, the share names and UUIDs on both sides, the policy names and frequencies, and the AD and DNS credentials that failover needs. In our case, this map was most of the work during the outage.
- **Make sure at least one replication job has completed** for every share before any change. The guide recommends that before any failover, and it's what makes the recovery copy worth anything.

## Command Reference

All of these read only, except the last one.

| Purpose | Command (on an FSVM) |
|---|---|
| Share names, UUIDs and Smart DR blocking | `afs share.list \| grep -i -E "Share name\|Share UUID\|Share blocking"` |
| One share's full block | `afs share.list \| awk -v RS= '/: Projects\n/'` |
| ZFS `readonly` per dataset, every FSVM | `allssh "for z in \$(df -k \| grep <share-uuid> \| awk '{print \$1}'); do echo \$z \$(sudo zfs get -Hp -o value readonly \$z); done"` |
| Datasets that are `on`, by name | `sudo zfs get -H -o name,value,source readonly \| grep -w on` |
| `readonly` under one folder, and a write test | `sudo zfs get -Hp -o name,value readonly $(df $P \| tail -1 \| awk '{print $1}')` |
| Used space of a share across all FSVMs | `allssh df -k \| grep <share-uuid> \| awk '{s+=$3} END {printf "%.2f GB used\n", s/1024/1024}'` |
| File server pairs (documented for manual failover) | `afs sync.list_fs_pairs` |
| **Changes state.** Only with Support, only on the last writer | `sudo zfs set readonly=off <dataset>` |

## Wrapping Up

Smart DR has three states, and every tool it gives you moves between them. Both sides on standby is outside all three, so none of those tools will help. When you find yourself there, the work is diagnosis first: find the layer that holds the lock, prove it with read-only commands, and decide which side was the last writer. Then open that side and only that side, with Support, and accept that the relationship will probably be rebuilt with a full sync.

The best fix is not getting there. Any change that touches a file server in a Smart DR pair, including moving it to another cluster, is a change to the pair, and it deserves a plan agreed with Support before it starts.
