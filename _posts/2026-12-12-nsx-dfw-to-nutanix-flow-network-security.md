---
layout: post
title: "Moving NSX Distributed Firewall Rules to Nutanix Flow Network Security"
date: 2026-12-12
categories: hybrid-infrastructure nutanix security migration
---

![Moving NSX DFW rules to Nutanix Flow Network Security](/assets/images/nsxflow_header.png)

Most VMware-to-Nutanix projects plan the VM migration in detail and treat the firewall as a line item: "migrate NSX policies to Flow". Then the first wave lands on AHV, and the questions start. Why did a VM that was locked down in NSX come up with no filtering at all? Where did the Drop rules go? Why is a rule that worked for years marked as non-migratable?

The answer to most of these is that NSX Distributed Firewall (DFW) and Nutanix Flow Network Security (FNS) don't think about traffic the same way. NSX evaluates an ordered rule table. FNS builds an allowlist around a group of VMs identified by categories. Nutanix Move 6.4 can convert a large part of an NSX rule base for you, but it converts the parts that fit the Flow model and tells you which parts don't. The rest is design work, and it's easier when you understand both models before you click Start Migration.

This post covers how each firewall evaluates traffic, what each NSX construct becomes in Flow, what Move converts and what it skips, the prerequisites on the Nutanix side, the Move workflow screen by screen, and a rollout order that keeps applications running while you switch firewalls.

| Written against | Version |
|---|---|
| Flow Network Security Next-Gen | 7.5.x guide (7.5.1 is the latest release in the 7.5 series) |
| Nutanix Move | 6.4 |
| Nutanix side | Prism Central pc.7.5 or later, AOS 7.5 or later, AHV 10.3 or later |
| VMware side | NSX Local Manager with Distributed Firewall policies |

When security policy migration first shipped in Move 6.0, the release announcement listed NSX 3.2.3 and 4.1.0 as the supported NSX versions. Check the release notes of the Move version you deploy for the current list before you plan around your NSX version.

## Two Different Ideas of a Firewall

### How NSX DFW evaluates traffic

The NSX DFW rule table is split into categories, and NSX evaluates the categories from left to right: Ethernet, Emergency, Infrastructure, Environment, then Application. Inside each category, rules are evaluated from the top down. The first rule that matches the traffic is enforced, and if its action is Allow, Drop or Reject, the search stops there for that packet.

VMware's own guidance for what goes where is a useful map for the migration later:

| NSX category | What VMware recommends putting there |
|---|---|
| Ethernet | Layer 2 rules |
| Emergency | Quarantine and allow rules |
| Infrastructure | Access to shared services such as AD, DNS and NTP |
| Environment | Rules between zones, for example production and development |
| Application | Rules between applications, application tiers or microservices |

Two details change how rules behave:

- **Jump to Application.** This action exists only in the Environment category. A rule with this action matches the traffic but doesn't end the search. The traffic continues to the Application category, and the Application rules decide what happens.
- **The default rule.** The last rule in the Application category is the Default Layer3 rule. Its action is Allow unless someone changed it to Drop or Reject. If it was changed, DHCP is blocked too, unless a rule above it allows DHCP.

![The NSX DFW evaluates categories left to right and rules top to bottom, first match wins](/assets/images/nsxflow_nsx_eval.png)

*Figure 1: NSX DFW evaluation. Order is everything: moving a rule up or down changes what it does.*
{: style="text-align: center;"}

The building blocks of an NSX rule are:

- **Groups.** A group can hold VMs, IP sets, MAC sets, segments, segment ports, Active Directory user groups and other groups. Membership can be static or dynamic, based on tag, VM name, OS name or computer name.
- **Services.** Protocols and ports.
- **Context profiles.** Layer 7 attributes such as an App ID, or a domain name (FQDN) for FQDN filtering. NSX learns the IP-to-name mapping for FQDN rules by snooping DNS.
- **Applied To.** Narrows the set of VMs that a rule is pushed to. Groups that contain only IP addresses, only MAC addresses or only AD groups can't be used in Applied To.
- **Action.** Allow, Drop or Reject.

In short, NSX is network-centric: a rule is a row in an ordered table, and its position matters as much as its content.

### How Flow Network Security evaluates traffic

FNS Next-Gen is built into the AHV hypervisor. It's a distributed stateful firewall for east-west traffic, working at Layer 3 and Layer 4. Its policy language is application-centric. You don't write rows in a table. You say which VMs make up an application, then which entities may talk to it (inbound) and which entities it may talk to (outbound).

Everything in that sentence is identified by **categories**, which are Prism Central's key/value tags, such as `AppType: Web` or `Environment: Production`. Because a policy follows the category, not the IP address, it keeps protecting a VM if the VM moves to another network or changes its IP.

FNS has four policy types:

| Policy type | Who creates it | What it does |
|---|---|---|
| Application | You | Secures a group of VMs with an inbound and an outbound allowlist. Also the policy type for VDI, using Active Directory groups |
| Shared service | You | Rules for common services such as DHCP, DNS, AD, NTP and SMTP. It takes precedence over isolation |
| Isolation | You | Blocks all traffic, in both directions, between groups of VMs identified by category |
| Quarantine | The system | Isolates a compromised VM. Strict blocks everything. Forensic blocks everything except traffic to and from your forensic tools |

Each policy runs in one of three modes. **Save** keeps it as a draft. **Apply (Monitor)** allows all traffic, including traffic the policy would block, and shows you both so you can tune the policy. **Apply (Enforce)** blocks everything the policy doesn't allow.

There's no rule order to manage between policies. Prism Central doesn't let you rank one policy above another of the same type. The ranking is between policy types and modes, and enforce always beats monitor:

1. Quarantine policy in enforce mode
2. Shared service policy in enforce mode
3. Isolation policy in enforce mode
4. Application policy in enforce mode
5. Any of the four types in monitor mode

![FNS priority between policy types and modes](/assets/images/nsxflow_fns_priority.png)

*Figure 2: FNS ranks policy types, not individual rules. An enforced isolation policy blocks traffic that an application policy allows.*
{: style="text-align: center;"}

Three properties of this model matter most when you come from NSX:

- **An application policy is an allowlist only.** Any category or subnet that isn't in the allowlist is blocked, and you can't add a "block this" entry. Nutanix's reasoning is that the list of things an application should talk to is short and stable, and the list of things it shouldn't is long and growing. Blocking between groups is the job of isolation and quarantine policies.
- **Rules add up per VM.** If a VM is on the allowlist in one policy, it's on the allowlist across all the policies that VM belongs to. The Next-Gen model also allows several policies with the same or overlapping secured entities, so you can split a big application into small policies.
- **A VM that no policy covers isn't filtered by Flow at all.** There's no global default rule like Default Layer3. If your NSX design relied on a default Drop at the bottom of the table, that protection doesn't carry over by itself. Every VM you care about has to be in a policy.

Inside a secured entity, VMs in the same category can talk to each other by default. That's the **intra-tier** rule, and its default is allow-all. You can change it to a specific service group, port or protocol, or to deny-all, for application and shared service policies. Isolation and quarantine policies don't have an intra-tier rule.

### Flow building blocks

| Building block | What it is | Limits worth knowing |
|---|---|---|
| Category | Key/value tag on a VM, subnet or VPC. Built-in keys include AppType, AppTier, Environment, Quarantine and ADGroups | Don't reuse system-defined names for your own categories |
| Category set | Several categories evaluated with AND, so it resolves to VMs that carry all of them | |
| Address group | A reusable set of IPv4 or IPv6 addresses or ranges | Bulk import from CSV, up to 20 groups per import. As a secured entity: IPv4 only |
| Service group | A reusable set of protocol and port combinations, built-in or custom | |
| Entity group | A combination of VMs, subnets, VPCs, Kubernetes pods or services, address groups or IPv4 addresses | When used as a secured entity, it protects only the VMs or vNICs in the intersection of its categories |

Two features have no direct NSX twin but are handy during a migration:

- **Securing one vNIC.** By default a policy applies to every vNIC of a VM. To protect only one interface, put a category on its subnet and use an entity group that combines the VM category with the subnet category. Nutanix's guide warns not to put the same category on both subnets and VMs.
- **Securing raw IP addresses.** An entity group made of address groups or IPv4 network addresses can be a secured entity, with an exception list for addresses you want to leave out. This is the closest thing to an NSX rule applied to an IP set.

## What Each NSX Construct Becomes

Put the two models side by side and the migration splits into four groups: things Move converts, things it converts that you should check, things you rebuild by hand, and things with no direct equivalent.

![Mapping of NSX constructs to Flow Network Security](/assets/images/nsxflow_mapping.png)

*Figure 3: What each NSX construct becomes in Flow, and who does the work.*
{: style="text-align: center;"}

| NSX | Flow Network Security | Notes |
|---|---|---|
| DFW policy (application rules) | Application policy | Move converts DFW application policies to FNS application policies |
| Group of VMs | Category name and value | Move uses the category key `NxMove` by default. You can change it |
| Group of IP addresses or subnets only | Address group | Converted by Move |
| Service (TCP, UDP, ICMPv4) | Service group | Source ports are treated as ANY. Nested services become one service group |
| Applied To | Secured entity | Move treats every rule as scoped to the whole DFW, whatever Applied To says. Check the secured entities it builds |
| Rule with the same group as source and destination | Inbound and outbound rules | Move doesn't create intra-tier rules from these. It sets intra-tier to Allow All on each secured entity. Create intra-tier rules yourself if you need them |
| Rule direction In, Out or In-Out | Inbound and outbound rules | Move treats every rule as In-Out |
| Emergency category, quarantine rules | Quarantine policy | Rebuild. Quarantine in Flow is system-defined: you put VMs in the `Quarantine: Strict` or `Quarantine: Forensic` category |
| Infrastructure category: AD, DNS, NTP, DHCP | Shared service policy | Rebuild. System categories exist for each service (below) |
| Environment category: zone separation | Isolation policy | Rebuild. Up to 32 entities per isolation policy, each with up to 10 categories |
| Drop and Reject rules | Allowlist design, isolation, quarantine | Move marks these rules non-migratable. An application policy has no deny entries |
| Context profile: App ID, FQDN | No equivalent | FNS Next-Gen 7.5 filters at Layer 3 and 4 and doesn't support FQDNs as inbound or outbound entities |
| Ethernet category (Layer 2 rules) | No rule-for-rule equivalent | Isolation policies do drop broadcast, unknown-unicast and multicast traffic between isolated groups |
| Default Layer3 rule | No equivalent | A VM in no policy isn't filtered. Plan coverage instead of a catch-all |
| Rule logging | Policy hit logs | Enable per policy. Logs stay on the hosts unless you configure a syslog server with the hit log module in Prism Central |

The shared service categories are fixed, with fixed ports, except SMTP:

| Service | Category | Ports | Protocol |
|---|---|---|---|
| Active Directory | `SharedService:AD` | 389, 636, 88 | UDP, TCP |
| DHCP | `SharedService:DHCP` | 67, 68 | UDP |
| DNS | `SharedService:DNS` | 53 | UDP, TCP |
| NTP | `SharedService:NTP` | 123 | UDP |
| SMTP | `SharedService:SMTP` | You define them | You define them |

Each shared service policy holds only one of these categories, so DNS, AD and NTP are three separate policies.

## What Move Converts, and What It Won't

Move 6.4 reads the NSX inventory, sorts every policy into migratable and non-migratable, and for policies with some of each, marks them as partially migratable. For non-migratable rules it shows the reason. The reasons come from this list in the Move 6.4 guide:

| Non-migratable | What to do instead |
|---|---|
| Disabled rules | Nothing, if they're truly dead. Delete them in NSX before the migration |
| Rules with negated source or destination groups | Rewrite as an allowlist of what should reach the secured entity |
| Rules with nested groups | Flatten the group in NSX, or build the equivalent category or entity group in Flow |
| Rules with action Drop or Reject | Isolation or quarantine policy, or simply leave the traffic out of the allowlist |
| Groups or rules with only IPv6 addresses | Build by hand. When a group mixes IPv4 and IPv6, Move takes only the IPv4 addresses |
| Services other than TCP, UDP or ICMPv4, and services such as FTP and IGMP_Leave_Group | Build a service group by hand where Flow supports the protocol |
| Groups of a type Move doesn't support | Check the reason in Move, then build the matching category or address group |
| VM groups with no VMs in them | Usually leftovers. Delete or ignore |
| Rules between ANY and an IP address or subnet | Rewrite with a category on the VM side |
| Rules only between IP addresses and subnets | No VM in the rule, so nothing for Flow to secure as written. Rethink it, or secure the IPs with an entity group |
| Rules with more than 250 IP addresses | Split the group |

Other behaviours worth knowing before you start:

- Move migrates from the NSX **Local Manager** only, not from NSX Global Manager.
- It supports a maximum of **50 security policies per migration plan** per Prism Central.
- An FNS policy created by Move can hold up to **80 rules**. Move warns when a policy would go over, and you split it, either by rule count in NSX rule order or by secured entity. If a split policy ends up with more than 16 secured entities, Move splits it again by rule count. Once you choose a split criterion for a policy, it can't be changed, even if you discard the plan and select the policy again.
- A policy can be migrated to a given Prism Central and project **once**. If you delete it from Flow afterwards, Move can't bring it back. You can migrate the same policy to several projects on the same Prism Central with separate plans.
- Split policies that were only partly migrated aren't supported. Create the missing ones by hand.
- If you add vCenter later, refresh the NSX provider in Move to see which policies apply to which VMs. You can't refresh NSX inventory while a plan is in progress.

## Prerequisites on the Nutanix Side

Get these right before you open Move. Most failed first attempts come from here, not from NSX.

| Requirement | Detail |
|---|---|
| Hypervisor | AHV only. AOS 7.5 or later, AHV 10.3 or later |
| Prism Central | pc.7.5 or later, hosted on one of the AHV clusters registered to it. In a scale-out Prism Central, all its VMs must be powered on |
| Network controller | Network Controller 5.0.0 or later. Enable Advanced Networking if you're enabling microsegmentation for the first time |
| Subnets | FNS secures only VMs on **network controller-managed VLANs** or in VPCs. VMs on VLAN basic subnets can appear as inbound or outbound sources and destinations, but can't be secured |
| Memory | Each Prism Central VM grows by 2 GB. Each AHV host needs 3 GB of userspace memory and 1 GB of kernel memory |
| Ports | AHV hosts must reach the Prism Central VMs on TCP 9446. That's how flow data reaches the visualization |
| Licence | A Flow licence. Without one you can try the feature for 60 days |
| Feature | Microsegmentation is off by default. Turn it on in Prism Central Settings, Microsegmentation, Enable Microsegmentation |

Some environments aren't supported by FNS Next-Gen 7.5: clusters with storage-only nodes, asymmetric routing, and ROBO deployments. If you run Nutanix Cloud Clusters, network controller-managed VLANs aren't supported on NC2 on AWS or Azure. VPCs are.

Two practical notes:

- When microsegmentation is enabled, Prism Central creates a container called `flow_data` on the cluster that hosts it. It holds the data behind the Flow visualization. Don't delete it.
- If you already run the legacy generation of Flow, upgrading to AOS 7.5 and pc.7.5 doesn't upgrade it to FNS 7.5. FNS 7.5 supports only the Next-Gen model, so the legacy version stays where it is. Sort out the generation before you migrate NSX policies into it.

Finally, decide on the target network before migrating policies. Move asks, per policy, whether the target is a VLAN or a VPC, and for a VPC, which VPC and which category.

## The Move Workflow, Screen by Screen

You can start a security policy migration on its own, from the **Security Policy** tab in Move, or from inside a VM migration plan. In a VM plan with Prism Central as the target, Move shows the NSX policies applied to the VMs you selected and tells you whether equivalent FNS policies already exist. If they don't, **Migrate Policies** takes you into the security policy plan. Move saves the VM plan as it is, and you resume it afterwards.

![The eight steps of a security policy migration plan in Move 6.4](/assets/images/nsxflow_move_flow.png)

*Figure 4: A security policy migration plan in Move 6.4.*
{: style="text-align: center;"}

### 1. Add the NSX environment

In Move, open **Security Policy**, then **Environments**, then **+ Add Environment**. Set the type to **NSX** and enter the NSX Manager's IP address or FQDN, a name for the environment, and the user name and password.

### 2. Add the Prism Central environment

Same place, type **Prism Central**. Enter the Prism Central IP address or FQDN, a name, and credentials. FNS must already be enabled on that Prism Central. If you'll use the same Prism Central for VM migration, tick **I also want to use this Prism Central for VM migration**.

### 3. Create the plan and pick source and target

Click **+ Create Policy Migration Plan**, name it and click **Proceed**. The Overview screen shows how Move maps NSX to FNS. Click **Next**. Under **Provide Plan Details**, pick the NSX source and the Prism Central target. If the target runs pc.7.6 or later, you also pick a project.

### 4. Select policies

The **Select Policies** screen has two tabs, **Migratable Policy** and **Non-Migratable Policy**. A partially migratable policy shows an exclamation mark next to its rule count. Hover over it to see how many rules won't migrate, and expand the policy to see each rule and its groups. Click a group to see the VMs or IP addresses in it.

Spend time on this screen. The non-migratable tab, with the reason for each rule, is the input for your manual work later. Copy it into your migration tracker before you continue.

### 5. Preview the building blocks

**Preview Building Blocks** shows what Move will create in Prism Central:

- NSX groups as Prism Central categories and values
- IP address-only and subnet-only groups as address groups
- NSX services as service groups

You can edit each one with the pencil icon, and rename every category key at once with **Bulk Prism Central category name**. This is the moment to replace `NxMove` with a naming standard you'll want to live with. Building blocks that were migrated in an earlier plan are marked **Migrated** and can't be edited. If Move finds a validation problem when you click Next, it stops and tells you what to fix.

### 6. Preview the FNS policies

**Preview FNS Policy** shows each FNS policy Move will create and which NSX policy it came from. If a policy would exceed 80 rules, click **Split Policy** and choose **Rule Count** or **Secured Entity**, then name the resulting policies.

**Edit Policy Details** shows the FNS and NSX versions of a policy side by side, with inbound, outbound and intra-tier rules. Here you can rename the policy, remove a group from the secured entities, or add one back. Removing or adding a group needs **Recreate FNS Policy**, which rebuilds the policy's rules.

### 7. Set the target network

Still in **Edit Policy Details**, set **Target Network Type** to VLAN or VPC. For a VPC, pick the VPC name, then either select an existing category or create a new one. To change several policies at once, select them and use **Actions**, **Change Target Network Details**.

### 8. Choose the mode and start

In the **FNS Policy Mode** column, choose **Save**, **Monitor** or **Enforce** for each policy, or for many at once with **Actions**, **Change FNS Policy Mode**. Then choose **Start Migration**, **Save** to start later from the dashboard, or **Cancel** to discard the plan.

For a first migration, choose **Monitor**. Monitor allows all traffic and shows what the policy would block, which is exactly what you want while the policy is new and the VMs may not even be on AHV yet.

When the plan completes, open it from the dashboard and use **View Policy details** to see what was created.

### Categories on the migrated VMs

A policy is only as good as the categories on the VMs. In a VM migration plan, **View Details** shows the mapping between the FNS policies, the VMs and the Prism Central categories. The plan also has **Category/Tag Settings**, where you can apply target categories to every VM in the plan, or map vCenter tags and categories to Prism Central categories.

After each cutover, open a few migrated VMs in Prism Central and check that they carry the categories the policies expect. A VM that arrives without its category is outside every policy, and so it's not filtered.

## A Rollout Order That Keeps Traffic Flowing

The worst outcome isn't a policy that's too loose. It's an application that breaks on the night of the cutover because a rule didn't come across. This order avoids both.

![Recommended rollout sequence](/assets/images/nsxflow_rollout.png)

*Figure 5: Policies go first in Monitor mode, VMs follow, enforcement comes last, one application at a time.*
{: style="text-align: center;"}

1. **Inventory NSX.** Export the rule base, the groups with their members, and the services. Note which rules actually see traffic. A rule with no hits for months is a candidate for removal, not migration.
2. **Clean up in NSX first.** Delete disabled rules and empty groups. Flatten nested groups where you can. Replace negations with positive groups. Every rule you fix in NSX is one less rule on the non-migratable list.
3. **Prepare Flow.** Network controller, network controller-managed VLANs or VPCs, memory, port 9446, licence, microsegmentation enabled. Agree a category naming standard before Move invents one.
4. **Migrate policies in Monitor mode.** Up to 50 per plan. Group plans by application so you can enforce application by application later.
5. **Migrate the VMs.** Check after each wave that categories landed. While a VM is still in vSphere, NSX keeps protecting it. Once it's on AHV, only Flow does.
6. **Watch the traffic.** In Monitor mode the policy view shows allowed and disallowed flows. Turn on policy hit logs for the policies you want an audit trail of, and send them to syslog if you need them off the hosts.
7. **Fill the gaps by hand.** Shared service policies for AD, DNS, NTP and DHCP. Isolation policies for your environment zones. The quarantine categories for your incident process. And a decision for every non-migratable rule: rewrite, replace or drop.
8. **Enforce one application at a time.** After a policy is enforced, Flow shows the traffic it denies as **discovered traffic** on the policy page. If something legitimate is being blocked, open the policy, click **Update**, and use **Allow** in the list view or **Allow Traffic** in the visual view to add it with the right service.

Do shared service policies early in step 7, before you enforce any isolation policy. Shared service traffic takes precedence over isolation, so AD, DNS and NTP keep working when you start isolating environments.

## Things That Catch People Out

- **The Default Layer3 rule doesn't exist in Flow.** If NSX ended in a default Drop, VMs in no Flow policy are now wide open. Coverage is something you check, not something you inherit.
- **Applied To is ignored by Move.** A rule that NSX applied to a narrow set of VMs may secure a wider set in Flow. Review the secured entities of each converted policy.
- **Intra-tier is Allow All after Move.** If NSX restricted traffic between VMs in the same group, that restriction becomes inbound and outbound rules, and the intra-tier rule is open. Tighten it by hand where it matters.
- **Monitor means allow.** A policy in Monitor mode doesn't block anything. Don't leave a migration "finished" with every policy in Monitor.
- **One VM in many policies.** Because rules add up per VM, a VM that's allowed something in one policy is allowed it everywhere. When a VM is reachable on a port you didn't expect, look at every policy it's in.
- **Layer 7 rules.** App ID and FQDN rules need a different design in Flow, for example address groups for the destination IP ranges, or a firewall in the traffic path. Plan these early. They're often the rules the security team cares most about.
- **Re-runs aren't free.** A policy migrates to a Prism Central and project once, and a split criterion sticks. Test the whole workflow on a small, non-critical application first.
- **Export a backup.** Flow can export security policies to a binary FLW file and import them into the same or a different Prism Central. Take one before and after each big change.

## Wrapping Up

Moving from NSX DFW to Flow is less a copy and more a translation from one firewall language to another. Move 6.4 does the mechanical part well. It turns VM groups into categories, IP groups into address groups and services into service groups, builds the application policies, and tells you exactly which rules it couldn't translate and why. What's left is the part that needs judgement: quarantine, shared services and environment isolation rebuilt as Flow policy types, Drop rules and Layer 7 rules redesigned, and coverage checked so that no VM lands on AHV outside every policy.

Run the policies in Monitor mode while the VMs move, then use what Flow shows you to tighten them before you enforce. Done in that order, the firewall change stops being the risky part of the migration and becomes something you can test and verify one application at a time.
