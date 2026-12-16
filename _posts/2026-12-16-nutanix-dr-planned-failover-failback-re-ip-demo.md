---
layout: post
title: "Nutanix DR on AHV: Planned Failover and Failback with a New IP Address"
date: 2026-12-16
categories: nutanix disaster-recovery
---

![Nutanix DR planned failover and failback with a new IP at the recovery site](/assets/images/dr_demo_header.png)

I built this lab to answer a simple question: what does it take to move a running Windows VM to a second site with Nutanix Disaster Recovery, give it a different IP address on the way, and bring it home again? Not the theory. The actual clicks, in order, starting from a clean setup.

The video below is the whole thing, about 18 minutes, from enabling Nutanix DR on both Prism Centrals to the failback. It has English captions: use the captions option in the player controls. This post is the written version: the lab, what has to be in place, each step with the menu path, and the things I'd check before doing it for real.

<video controls preload="metadata" poster="/assets/images/dr_demo_poster.jpg" style="width:100%;max-width:960px;display:block;margin:0 auto;" src="/assets/videos/Nutanix%20DR%20Demo%20Final%20v12.mp4">
  <track kind="captions" src="/assets/videos/Nutanix%20DR%20Demo%20Final%20v12.vtt" srclang="en" label="English">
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

Two sites, which I'll call A and B. Each is a single-node AOS 7.5 cluster managed by its own Prism Central 7.5. Both sit on the same subnet. The Windows VM, `DR_Test`, runs on site A with a static address ending in .80. After the failover it runs on site B on .180, and after the failback it is back on .80.

![The two-site lab, the protection policy and the recovery plan](/assets/images/dr_demo_architecture.png)

*Figure 2: The lab. Two Prism Centrals paired as availability zones, one VM, one protection policy and one recovery plan.*
{: style="text-align: center;"}

Two objects drive everything that happens in the demo:

- A **protection policy**, `Demo_DR`, that picks the VM by a category and replicates it from cluster A to cluster B asynchronously.
- A **recovery plan**, `DR_DEMO_Plan`, that holds the power-on order and the network and IP mapping. It's the plan that gets run when you fail over or fail back.

One limit of this lab is worth saying up front. I couldn't add a second VLAN, so both sites share a subnet and the new address is a different address inside the same subnet. In a design with different subnets, the network settings of the recovery plan are where you map one network to the other.

## What Has to Be in Place First

Nutanix lists the requirements for static IP mapping in the DR guide. For pc.7.5 they are:

- Both clusters on AOS 5.17 or later.
- The VMs have static IP addresses on the primary side.
- NGT 1.5 or later installed inside each VM.
- At least one empty CD-ROM slot on each VM, so NGT can be mounted at the recovery side.
- The VMs can reach the Controller VM from both sites.
- The recovery plan has VM-level IP mapping configured.

In my lab that meant a Windows VM with a static IP set inside Windows, NGT installed, and an empty CD-ROM drive.

## Building It

### 1. Enable Nutanix DR on both Prism Centrals

In Prism Central, open the settings and choose to enable Nutanix Disaster Recovery. The page runs prechecks first, and if they pass, you click **Enable**. A pop-up tells you that Prism Central will be scaled up as part of this. Do it on both Prism Centrals and wait for each one to show as enabled.

### 2. Pair the availability zones

In Prism Central, open the availability zones page. From the Prism Central at site A, connect to the availability zone at site B with its Prism Central address and credentials. You do this once, from one side. Afterwards I checked from the other side: site A is listed in the availability zones at site B, and site B in the list at site A.

### 3. Create the category and the protection policy

I created the category in the admin center: **Categories > New Category**, with the key `demo` and the value `Windows`. Prism shows it as `DEMO : Windows`. You can add other values later, for Linux or anything else.

Then I assigned the VM to it: **Infrastructure > Compute > VMs**, select `DR_Test`, then **Actions > Manage Categories**, search for the category and add it. Back in the category view, the VM shows up under it.

Before building the policy I checked the VM again: NGT installed, an IP set manually in Windows, and the VM answering on that address.

The policy is created from the protection policies page in Prism Central:

1. **Locations:** the primary location and its cluster, which holds the VM, and the recovery location and its cluster. I chose to start replication immediately. You can also pick a time.
2. **Schedule:** **Configure**, protection type **Asynchronous**, and an RPO of 6 hours. I keep one recovery point on both the primary and the recovery side.
3. **Entities:** **Add Category**, pick `DEMO : Windows`, then **Create Policy**.

In the video I explain that I use six hours here because of the one-node lab, and that in a real design the RPO follows the application's requirements. Nutanix describes asynchronous RPOs as ranging from 1 hour to 24 hours.

Because the policy selects VMs by category, any VM I tag later is protected without touching the policy again.

### 4. Check the first recovery point

Under **VM Recovery Points** you can see the entity once replication has started. I waited for a recovery point of the VM at site B before building the recovery plan. In the video this wait is sped up.

### 5. Create the recovery plan and the IP mapping

On the Prism Central at site A, open the recovery plans page and create a plan. The plan is a runbook for the failover: you set the boot order if it has several VMs, and the network and IP mapping if the VM changes its IP.

1. **General:** the name, the local availability zone as the primary location and the Prism Central at site B as the recovery location. The failover execution mode is manual, since I'm not configuring Metro.
2. **VMs:** add `DR_Test`. It's listed because it already has recovery points at the other site.
3. **Network Settings:** I mapped the production network only. The test networks stay unconfigured, because the demo doesn't run a test failover. I selected the subnet the VM is attached to on the primary side, and the target subnet on the other side. In this lab it is the same subnet, because of the limit above.

Then I ticked **Enable Static VM IP Mapping**. In the video I explain what happens if you stop there: with different subnets, the VM would keep its last octet on the new subnet. A VM on .80 would come up on .80 of the target network. To choose a different address, open **Details > Custom VM IP Mapping > + Add**:

- The VM appears in this list only if NGT is installed and enabled on it.
- The VM's current IP is detected automatically, and I changed .80 to .180.

Save, and **Create**. The plan then shows up in the recovery plans of the Prism Central at site B too.

The whole build, as one picture:

![From zero to failback: the build steps and the run steps](/assets/images/dr_demo_flow.png)

*Figure 3: Five build steps done once, then five run steps. The two highlighted run steps are the planned failover and the failback.*
{: style="text-align: center;"}

## Running It

### Before

From the VM console at site A I created a file on the desktop. It's my cheap proof, later, that the data followed the VM.

### Validate

On the Prism Central at site B I opened the recovery plan and ran **Validate**. It goes through the networks and the IP mapping to make sure they're assigned correctly. In my lab it also showed a license warning, because the lab runs on trial licenses. The dialog says that recovery might fail because the Prism Element clusters don't have the license that advanced features need. It's not critical for a demo, so I carried on with **Execute Anyway**. On a production system I would treat that warning differently.

### Planned failover

The failover starts from the same recovery plan on the Prism Central at site B, with **Failover** in the actions. There are two types:

- **Planned failover**, for planned activity such as maintenance, or for testing a failover and failback.
- **Unplanned failover**, for a disaster where the primary site isn't available. It uses the latest recovery point.

I chose **Planned Failover**, left **Live Migrate Entities** unticked, and checked that the direction was from the primary location to the local availability zone, the site where I'm running it. The same license warning appeared and I chose **Execute Anyway** again. Then I confirmed the failover.

The Tasks page of the plan shows the progress. In the video I describe the sequence as an initial replication of the data, a power-off of the VM at the primary site, a final replication of what changed, and then the VM being registered and powered on at the recovery site. On screen, the task list shows **Migrating VM**, which took about one minute and fourteen seconds in this run, then **Powering ON VM**, about ten seconds, and then **Static IP Validation** for the VM. When I searched for the VM at site A afterwards, it was no longer registered there.

### Proof at site B

At site B I searched for the VM and opened its console. The file from the desktop is there, and the VM has taken the new address, .180. As I say in the video, the reverse replication from site B back to site A is configured automatically after the failover, which is what the failback relies on.

Before the failback I changed that file on the VM at site B, so I could check afterwards that the change travels back too.

### Failback

Failback uses the same recovery plan, run from the Prism Central at site A: **Failover**, then **Planned Failover**. The license warning showed up once more. When the tasks finish, the VM is gone from site B and registered at site A. On its console the file shows the change I made at site B, and the VM has its original address, .80.

## What I'd Check Before Doing This for Real

- **Licensing.** My lab runs on trial licenses, and both Validate and Failover warned about it. Check the licenses on both clusters before you rely on this in production.
- **DNS.** The IP mapping changes the address, so anything that resolves the VM by name needs to follow it. Check name resolution after a failover.
- **Linux guests.** Keeping a static address through a failover needs NetworkManager managing the interface, with `nmcli` 0.9.10.0 or later. This demo is Windows, so it doesn't apply here, but it's the first thing I'd look at for Linux.
- **Test failover.** Nutanix DR also has a test failover, which I didn't use in this demo. For a real environment I'd run one before the first planned failover.
- **Both directions.** The recovery plan is what gets run for the failback too. It's worth running a failback in the lab once, so the first time you do it isn't in front of anyone.

If you watch the video and spot something I should have shown, or a setting you'd do differently, I'd like to hear it.
