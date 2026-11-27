---
layout: post
title: "Reading Nutanix NCC Results the Right Way"
date: 2026-11-25
categories: hybrid-infrastructure nutanix operations
---

![Reading Nutanix NCC results](/assets/images/ncc_header.png)

Nutanix Cluster Check (NCC) is what Nutanix asks you to run before every upgrade, the first tool to reach for when a cluster looks wrong, and the tool most people run without really reading. A full run checks hundreds of things and ends with a short table of counts. It's tempting to look at that table, see a few warnings, and move on. The useful information is above the table, in the lines that say which check failed, on which node, why, and where to read more.

This post is about reading that output properly: what each status means, how a result is laid out, the order to work through it in, and how to recheck one thing without running everything again. It also covers the Health dashboard in Prism, which is NCC with a different view, and the settings there that can hide problems if you change them carelessly.

| Written against | Version |
|---|---|
| NCC | 6.0.0 (requires AOS 7.6 and Prism Central pc.7.6 or later) |
| Prism Element | 7.6 |
| Applies to | AHV and ESXi clusters, and Prism Central |

## What NCC Actually Is

NCC is software that lives on the cluster itself. It runs hundreds of checks continuously in the background, and depending on what it finds, it raises an alert in Prism or automatically opens a Nutanix Support case. It can run as long as the individual nodes are up, whatever state the cluster is in, so it's still useful when the cluster is in trouble.

Two words appear everywhere in NCC:

- A **plugin** is one check, or a small group of related checks. When people say "the NTP check", they mean a plugin.
- A **module** is a group of plugins with a common purpose, or a group of other modules. For example, `health_checks` contains `network_checks`, which contains the NTP plugin.

So a check's full name reads like a path: `health_checks network_checks check_ntp`. You'll see the same path in the output, and you'll use it to rerun that one check.

## The Five Statuses

Every check finishes on its own, independently of the others, with one of five statuses. The Nutanix definitions are more precise than most people assume:

![The five NCC statuses and what each one asks of you](/assets/images/ncc_status.png)

*Figure 1: The five NCC statuses. Only PASS and INFO let you go ahead with an upgrade.*
{: style="text-align: center;"}

| Status | What Nutanix means by it | What you do |
|---|---|---|
| **PASS** | The tested part of the cluster is healthy. A check also returns PASS when it **doesn't apply** to your cluster | Nothing |
| **INFO** | The check returned an expected value that can't be judged as pass or fail. Sometimes the message is a **Nutanix recommendation** to apply as soon as possible | Read it. It may be a recommendation, not just information |
| **WARN** | The check returned an unexpected value that **you must investigate** | Resolve it as soon as possible |
| **FAIL** | The tested part of the cluster is not healthy and **needs immediate action**. If you don't act, the cluster might become unavailable or need Nutanix Support | Fix it now |
| **ERR** | The **check itself failed to run**. It's an error in running the check, not necessarily in the cluster, and it means NCC **couldn't confirm** a PASS, INFO, WARN or FAIL | Find out why it didn't run, then run it again |

Three of these deserve a second look:

- **PASS can mean "not applicable".** A PASS on a check for a feature you don't use tells you nothing about the cluster.
- **ERR is not a pass.** It means NCC doesn't know. An ERR on a disk check is an unchecked disk, not a healthy one.
- **INFO isn't always background noise.** Some INFO messages are recommendations Nutanix wants you to apply.

The upgrade rule follows from these definitions. Before any upgrade, Nutanix asks you to resolve **anything that isn't INFO or PASS**, which means every WARN, FAIL and ERR. If you can't resolve something, the guidance is to contact Nutanix Support before you continue.

## Running NCC

### From Prism Element

In the **Health** dashboard, open **Actions > Run Checks** and choose:

- **All checks:** the full run.
- **Only Failed and Warning Checks:** reruns only what failed or warned in earlier runs. Useful after you've fixed things.
- **Specific Checks:** type the check names; the box autocompletes.

You can tick the option to email the report, if alert emails are configured. The run shows up in the **Tasks** dashboard as succeeded or aborted, and the Health summary updates with the results. One limitation: while checks are running from the web console, you can't collect logs at the same time.

### From a CVM

Log in to any CVM and run:

```bash
nutanix@cvm$ ncc health_checks run_all
```

By default, the output is written to `/home/nutanix/data/logs/ncc-output-latest.log` on that CVM. With `run_all`, NCC runs only the **non-intrusive** checks by default.

### On Prism Central

There are two different things here:

- **Checks for Prism Central itself** run only from the command line. Log in to the Prism Central VM and run the same `ncc health_checks run_all`. The Prism Central web console can't run NCC on itself.
- **Checks for the clusters Prism Central manages** can be started from the Prism Central web console with **Help > Troubleshooting > Run Cluster Checks**, if the clusters run AOS 7.3 or later and Prism Central is pc.7.5 or later. Select the clusters, and the report goes by email to the alert email address. If no alert email is configured, add a recipient in the dialog, or the report isn't generated.

Before any upgrade, Nutanix asks you to run NCC on both Prism Element and Prism Central.

## How a Result Is Laid Out

NCC output looks dense, but every failing check follows the same pattern. Here's a trimmed example, based on the sample output in Nutanix's knowledge base articles. The IP addresses and counts are illustrative:

```text
Running /health_checks/network_checks/check_ntp on all nodes       [ FAIL ]
------------------------------------------------------------------------+
Detailed information for check_ntp:
Node 10.10.10.21:
FAIL: NTP is not configured on CVM.
Refer to KB 4519 for details on check_ntp
or Recheck with: ncc health_checks network_checks check_ntp --cvm_list=10.10.10.21

+-----------------------+
| State         | Count |
+-----------------------+
| Pass          | 1     |
| Fail          | 1     |
| Total Plugins | 2     |
+-----------------------+
Plugin output written to /home/nutanix/data/logs/ncc-output-latest.log
```

![The parts of an NCC result](/assets/images/ncc_anatomy.png)

*Figure 2: The parts of a failing check: the check path and status, the node, the message, the KB and recheck line, the summary and the output file.*
{: style="text-align: center;"}

Read it from the top:

1. **The check path and status.** `/health_checks/network_checks/check_ntp` tells you the module and the plugin, and the status sits at the end of the line.
2. **The node.** `Node 10.10.10.21:` tells you where the problem is. A check can list several nodes, each with its own message.
3. **The message.** The actual finding, with its own status prefix. One check can return different messages on different nodes.
4. **The KB and the recheck command.** Most checks point to a knowledge base article for that check, and give you the exact command to rerun only that check on only that node.
5. **The summary.** The table counts results by state, and the last line tells you where the full output was written.

## A Triage Routine That Works

![The order to work through NCC results](/assets/images/ncc_triage.png)

*Figure 3: Read the summary, work from FAIL down to INFO, recheck each fix on its own, and finish with a full run.*
{: style="text-align: center;"}

1. **Start with the summary table,** so you know how much work there is.
2. **Work in order of severity:** every FAIL first, then WARN, then ERR, then read the INFO messages. FAIL is the only status Nutanix describes as needing immediate action.
3. **For each check, note the nodes.** The same check failing on every node usually points to something configured cluster-wide, such as NTP or DNS servers. A check failing on one node points to that node. This pattern tells you where to look before you open the KB.
4. **Open the KB.** The KB for each check explains what it tests, the thresholds it uses, and the steps to fix it. The Nutanix knowledge base has an article for most NCC health checks, and they're updated regularly. Search the knowledge base for "NCC Health Check" and the check name.
5. **Fix, then recheck only that check.** Use the recheck command NCC printed, or run the check by name. Some fixes need time to show; the NTP KB, for example, says to wait 10 to 15 minutes after a configuration change before rechecking.
6. **Rerun everything that failed** in one go:

   ```bash
   nutanix@cvm$ ncc --rerun_failing_plugins=True
   ```

7. **Finish with a full run** before you close the ticket or start the maintenance window.

### Handling ERR

An ERR is a check that couldn't run, so the cluster part it covers hasn't been checked. Rerun that check on its own. If it still returns ERR, treat it like a FAIL you can't see. Don't start an upgrade over it; open a case with Nutanix Support and include the output.

Also check that the check is enabled. If a check is turned off in the Prism web console, you **can't run it from the NCC command line** until you turn it back on in the web console.

## Rechecking Just What You Need

You rarely need `run_all` twice. These commands come from the NCC guide and the KB articles:

```bash
# List the health check categories
nutanix@cvm$ ncc health_checks

# List the checks in one category
nutanix@cvm$ ncc health_checks hypervisor_checks

# Run one check
nutanix@cvm$ ncc health_checks network_checks check_ntp

# Run one check on one CVM only
nutanix@cvm$ ncc health_checks network_checks check_ntp --cvm_list=10.10.10.21

# Run two or more checks: commas only, no spaces
nutanix@cvm$ ncc health_checks system_checks --plugin_list="cluster_version_check,cvm_reboot_check"
```

Running `ncc` with no arguments shows the modules you can run, with a column that marks each item as a module or a plugin and as intrusive or non-intrusive.

The `ncc -help` command lists every NCC flag. Nutanix says to use these flags only under the direction of Nutanix Support, because they override the default configuration of the checks.

## Three Results, Read Properly

### check_ntp (KB 4519)

This check confirms that the CVMs (and Prism Central VMs) and the hosts can synchronize with their configured NTP servers, and that time isn't drifting across the cluster. The host part doesn't run on Prism Central.

| You see | It means |
|---|---|
| INFO | The NTP servers on the hypervisor are different from the cluster's |
| WARN | NTP is not configured on a host |
| FAIL | NTP is not configured on a CVM, or a hypervisor isn't synchronizing with any NTP server |
| ERR | NCC failed to run `ntpq` on the host |

The KB's guidance: configure at least one, preferably three or more, reliable NTP servers outside the cluster, on both the CVMs and the hosts, with the same list on both. On AHV, Prism configures both; on ESXi, you add the servers to each host. If you use hostnames, DNS must resolve them, and UDP 123 must be open. Avoid Windows time sources and NTP servers running as VMs on the same cluster.

One warning from that KB is worth repeating: if a CVM's clock is **ahead** of the NTP source, the cluster blocks synchronization. Don't set the clock back by hand. Contact Nutanix Support.

### cluster_services_status (KB 3378)

This check looks for CVM services that logged a FATAL error and restarted in the last 24 hours. It runs every 10 minutes and fails if a service hits a FATAL 5 times on one CVM, or 10 times across the cluster in a day. On clusters of 10 nodes or fewer, the cluster-wide threshold is the number of nodes.

A FAIL here names the services, for example `Components core dumped in last 24 hours: ['cerebro', 'curator']`. This one isn't fixed by changing a setting. The KB's steps are about collecting evidence for Support:

```bash
# List the core dumps on every CVM
nutanix@cvm$ allssh 'ls -ltr /home/nutanix/data/cores'

# Collect the last 24 hours of logs
nutanix@cvm$ logbay collect --aggregate=true --duration=-24h
```

The Logbay bundle is written to `/home/nutanix/data/logbay/bundles/`. On large clusters, the KB suggests running Logbay without `--aggregate` and uploading the bundle from each CVM. Open a case and attach the output and the bundle.

### pcvm_disk_usage_check (KB 5228)

This one runs on Prism Central. It checks disk and partition usage on the Prism Central VM: the data disks and the root, home, CMSP and upgrade partitions. It runs every 5 minutes and raises an alert after 5 consecutive failures. Don't leave these warnings for upgrade day: a full partition on the Prism Central VM is one more thing you'd have to fix in the middle of a maintenance window.

## The Health Dashboard Is NCC Too

The **Health** dashboard in Prism Element shows the same checks over time. On the right, the **Checks** tab can be filtered by status (Passed, Failed, Warning, Error, Off) and by type (Scheduled, Not Scheduled, Event Triggered). Clicking a check shows its history, how often it failed, and a graph of passes and failures.

**Actions > Manage Checks** is where you see the detail and change the behavior of each check:

- The middle column describes what the check does, its schedule, and its history across hosts, disks or VMs. The right column lists causes and resolutions.
- **Run Check** runs it now.
- **Turn Check Off** disables it.
- **Alert Policy** sets which severities raise an alert. Some checks have two thresholds; the disk space example in the guide warns at 90% and goes critical at 95%.
- **Auto Resolve These Alerts** clears an alert automatically when the condition is resolved, or when the event hasn't happened again for 48 hours. It's on by default.
- **Parameters** changes the thresholds of checks that have them, for example host CPU usage.
- **Schedule** changes how often the check runs. Default intervals range from once a minute to once a day. Nutanix doesn't recommend changing them unless Support asks.

Be careful with **Turn Check Off**. A check that's off shows as **Off** on the dashboard, raises nothing, and can't be run from the command line either. Turning off a noisy check removes the noise and also the warning on the day it matters. Fix the cause or adjust the threshold instead, and record why if you do turn a check off.

Running NCC from the command line also updates the cluster health score in Prism.

## Keep NCC Current and Consistent

- **Use the same NCC version everywhere:** on every node in the cluster, and on Prism Central and every cluster it manages. Mixed versions mean Prism Central and the clusters don't get the full set of NCC features.
- **Reinstall NCC after adding nodes.** New nodes might not have the latest NCC version.
- **Keep it current, and upgrade it with LCM.** Nutanix recommends keeping NCC up to date to get the latest checks. One-click NCC upgrade isn't supported on LCM 3.1 and later. NCC also comes first in [the Nutanix upgrade order](/hybrid-infrastructure/nutanix/lifecycle/2026/11/20/nutanix-upgrade-aos-ahv-prism-central-lcm.html), right after the LCM inventory.
- **Check the version** in Prism under your user name, **About**. NCC 6.0.0 needs AOS 7.6 and Prism Central pc.7.6 or later.

## Schedule It and Share It Safely

### A regular NCC run by email

NCC can run on a schedule and email the results. It's off by default. In the Health dashboard, choose **Actions > Set NCC Frequency** and pick **every 4 hours**, **every day** at a time you choose, or **every week** on the days and time you choose. The report goes to the recipients in the Alert Email Configuration, and the schedule survives AOS and NCC upgrades.

Two details from the guide:

- NCC results emailed to Nutanix Support **don't open a support case** by themselves.
- After you **add a node**, check that the email settings are still there.

### Sending output outside your team

If the output has to leave your organization, NCC can anonymize it:

```bash
nutanix@cvm$ ncc health_checks run_all --anonymize_output=1
```

### A note on passwords

Some checks run nCLI commands, and the NCC guide warns that if a check asks for the nCLI password, **the password is logged in plain text**. Run NCC from a CVM session you're already logged in to; nCLI doesn't need a password there.

## A Checklist You Can Copy

| When | Check |
|---|---|
| Every run | Read the summary, then every FAIL, WARN and ERR with its nodes and KB |
| | INFO messages read for recommendations |
| | PASS results on checks that don't apply to you not counted as proof of health |
| | Fixes rechecked one by one, then `ncc --rerun_failing_plugins=True`, then a full run |
| | Any ERR rerun; if it persists, a case opened |
| Before an upgrade | Full NCC on Prism Element and Prism Central, nothing left but PASS and INFO |
| Configuration | Same NCC version on all nodes, Prism Central and managed clusters |
| | NCC reinstalled after adding nodes |
| | No checks turned off without a recorded reason |
| | Check schedules left at their defaults unless Support asked |
| | NCC frequency set and alert email recipients configured |
| Sharing | `--anonymize_output=1` when the output leaves your organization |

## Closing Thoughts

NCC is only as useful as the reading. The table at the end tells you how much work there is; the lines above it tell you what the work is. Read FAIL before WARN, treat ERR as a question rather than an answer, check whether a PASS even applies, and rerun only what you fixed. Done that way, an NCC run before a maintenance window takes minutes and finds the problem that would have stopped the upgrade halfway.

*Statuses, commands and settings in this post follow the NCC 6.0.0 guide, the Prism Element 7.6 guide, and the Nutanix knowledge base articles for the checks discussed. Check the KB for your own NCC version, because check behavior and thresholds can change between releases.*
