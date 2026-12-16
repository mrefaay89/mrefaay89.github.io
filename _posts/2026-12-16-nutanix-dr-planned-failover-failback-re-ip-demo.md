---
layout: post
title: "Nutanix DR on AHV: Planned Failover and Failback with a New IP Address"
date: 2026-12-16
categories: nutanix disaster-recovery
---

![Nutanix DR planned failover and failback with a new IP at the recovery site](/assets/images/dr_demo_header.png)

I built this lab to answer a simple question: what does it take to move a running Windows VM to a second site with Nutanix Disaster Recovery, give it a different IP address on the way, and bring it home again? Not the theory. The actual clicks, in order, with nothing prepared off camera except the prerequisites.

The video below is the whole thing, about 18 minutes, from enabling Nutanix DR on both Prism Centrals to the failback. This post is the written version: the lab, what has to be in place, each step with the exact menu path, and the things I'd check before doing it for real.

<video controls preload="metadata" poster="/assets/images/dr_demo_poster.jpg" style="width:100%;max-width:960px;display:block;margin:0 auto;" src="/assets/videos/Nutanix%20DR%20Demo%20Final%20v12.mp4">
  Your browser doesn't play embedded video. The file is at /assets/videos/Nutanix%20DR%20Demo%20Final%20v12.mp4.
</video>

*Figure 1: The full demo, from configuration to failback (about 18 minutes).*
{: style="text-align: center;"}

| Written against | Version |
|---|---|
| AOS | 7.5, single-node clusters |
| Prism Central | pc.7.5 |
| Guest | Windows VM with Nutanix Guest Tools (NGT) |
| Replication | Asynchronous, RPO 6 hours |

## The Lab

Two sites, which I'll call A and B. Each is a single-node AOS 7.5 cluster with its own Prism Central 7.5. Both sit on the same subnet. The Windows VM, `DR_Test`, runs on site A with a static address ending in .80. After the failover it runs on site B on .180, and after the failback it is back on .80.

![The two-site lab, the protection policy and the recovery plan](/assets/images/dr_demo_architecture.png)

*Figure 2: The lab. Two Prism Centrals paired as availability zones, one VM, one protection policy and one recovery plan.*
{: style="text-align: center;"}

Two objects drive everything that happens in the demo:

- A **protection policy**, `Demo_DR`, that picks the VM by a category and replicates it from cluster A to cluster B asynchronously.
- A **recovery plan**, `DR_DEMO_Plan`, that holds the order in which VMs power on and the IP mapping. The plan is what gets run when you fail over or fail back.

One limit of this lab is worth saying up front. I couldn't add a second VLAN, so both sites share a subnet and the new address is a different address inside the same subnet. The mechanism is the same when the sites have different subnets but in that design the network settings of the recovery plan are where you map one network to the other.

## What Has to Be in Place First

Nutanix lists the requirements for static IP mapping in the DR guide. For pc.7.5 they are:

- Both clusters on AOS 5.17 or later.
- The VMs have static IP addresses on the primary side.
- NGT 1.5 or later installed inside each VM.
- At least one empty CD-ROM slot on each VM, so NGT can be mounted at the recovery side.
- The VMs can reach the Controller VM from both sites.
- The recovery plan has VM-level IP mapping configured.

In my lab that meant a Windows VM with a static IP set inside Windows, NGT installed, and an empty CD-ROM drive. I also made sure the storage container had the same name on both clusters, and that both clusters and both Prism Centrals ran the same versions.

The first part of the video shows all of this in Prism: both clusters and their versions, the container on each side, the static address in Windows and NGT on the VM. Static IP mapping depends on them, so I'd check them before you start and not during a failover.

## Building It

### 1. Enable Nutanix DR on both Prism Centrals

In Prism Central, go to **Settings > Setup > Enable Nutanix Disaster Recovery** and click **Enable**. Do this on both Prism Centrals. The prechecks look at the cluster registration and the iSCSI data services IP, so both need to be in place before the button works.

### 2. Pair the availability zones

From the Prism Central at site A, go to **Infrastructure > Administration > Availability Zones > Connect to Availability Zone**. Choose **Physical Location**, enter the address and credentials of the Prism Central at site B, and connect. You do this once, from one side. Afterwards site B shows up as a paired availability zone.

### 3. Tag the VM and create the protection policy

I gave the VM a category, `DEMO : Windows`. The protection policy selects VMs by that category, which means any VM I tag later is protected without touching the policy again.

Then **Infrastructure > Data Protection > Protection Policies > Create Protection Policy**:

1. **Locations:** cluster A as the primary, cluster B as the recovery location, and replication starts immediately.
2. **Schedule:** **Configure > Asynchronous**, with an RPO of 6 hours.
3. **Entities:** **+ Add Category**, pick `DEMO : Windows`, then **Create Policy**.

Asynchronous replication takes a recovery point on the schedule and sends it to the other site. Nutanix describes the asynchronous range as 1 to 24 hours, and 6 hours is well inside it. For a lab demo it's plenty.

### 4. Wait for the first recovery point

I kept recording until a recovery point of the VM showed up at site B, and only then built the recovery plan. In the video this wait is sped up.

### 5. Create the recovery plan and the IP mapping

On the Prism Central at site A, **Infrastructure > Data Protection > Recovery Plans > Create Recovery Plan**:

1. **General:** the primary location is site A, the recovery location is site B, and the failover is manual. The plan is named `DR_DEMO_Plan`.
2. **Power On Sequence:** add the VM.
3. **Network Settings:** both sides use the same subnet in this lab. Tick **Enable Static VM IP Mapping**, choose **Custom VM IP Mapping** and use **+ Add VM**.

Custom VM IP Mapping asks for three addresses per VM, each with its prefix length:

| Field | What it is | In the demo |
|---|---|---|
| Production (recovery) | The address the VM takes when it runs at site B | .180 |
| Test Failover (recovery) | The address of the test copy at site B | A separate free address |
| Test Failback (local) | The address of a test copy brought up at site A | A separate free address |

The Production address at site A, the one the VM already has, I left as it was. The two test addresses must be free. The point of a separate test address is that a test failover never collides with the VM that is still running.

The whole build, as one picture:

![From zero to failback: the build steps and the run steps](/assets/images/dr_demo_flow.png)

*Figure 3: Five build steps done once, then six run steps. The two highlighted run steps are the planned failover and the failback.*
{: style="text-align: center;"}

## Running It

### Before

On the VM console at site A I ran `ipconfig` to show the address ending in .80, and showed a text file I'd put on the desktop. That file is my cheap proof, later, that it is the same machine with its data.

### Validate

From the Prism Central at site B, select the plan and choose **Actions > Validate**, then proceed. In the demo, validation checks the recovery points, the networks, and CPU and memory on site B. I ran it before the test and before the failover.

### Test failover, then clean up

Still on the Prism Central at site B, **Actions > Test > Test**. This brings up a copy of the VM at site B without touching the running one. In the demo it came up on the Test Failover address, which is the proof that the IP mapping works before you do anything real.

When you're done, use **Clean Up Test Entities**. That removes the test VM. I'd leave the removal to the plan and not delete the test VM by hand.

### Planned failover

This is the real move, and I ran it from the recovery site, the Prism Central at site B: **Actions > Failover**.

- **Failover Type:** Planned Failover.
- **Live Migrate Entities:** left unticked. This demo is a regular planned failover, not a live migration.
- **Advanced Settings > Post Failover Protection:** Auto Protect.

Then type `Failover` to confirm and click **Failover**. A planned failover is the one to use when you have a maintenance window and want to move on purpose.

### Proof at site B

When the task completes, open the VM console at site B. In the demo, `ipconfig` shows the new address ending in .180, the text file from the desktop is still there, and the new address answers a ping.

### Failback

Failback uses the same recovery plan, run from the other side. On the Prism Central at site A: **Actions > Failover > Planned Failover**. When it finishes, `ipconfig` shows the original address again, .80.

## What I'd Check Before Doing This for Real

- **DNS.** The IP mapping changes the address. DNS server addresses aren't carried over by default, and Nutanix points to in-guest scripts for that. Check name resolution inside the VM after a test failover, not after the real one.
- **Linux guests.** Keeping a static address through a failover needs NetworkManager managing the interface, with `nmcli` 0.9.10.0 or later. This demo is Windows, so it doesn't apply here, but it's the first thing I'd look at for Linux.
- **The test addresses.** Pick free addresses and write them down next to the production ones. A test failover on an address that's already in use is a confusing way to find out.
- **Run the test first.** A test failover shows you the IP mapping working before it matters.
- **Both directions.** The recovery plan is what gets run for the failback too. It's worth running a failback in the lab once, so the first time you do it isn't in front of anyone.

If you watch the video and spot something I should have shown, or a setting you'd do differently, I'd like to hear it.
