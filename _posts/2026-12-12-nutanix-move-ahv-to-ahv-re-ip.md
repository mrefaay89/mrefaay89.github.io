---
layout: post
title: "Re-IP After Nutanix Move When Move and DR Can't Do It"
date: 2026-12-12
categories: hybrid-infrastructure nutanix migration
---

![Re-IP after Nutanix Move with a staged first-boot job](/assets/images/reip_header.png)

Moving VMs from one AHV cluster to another sounds like the easy migration. Same hypervisor, same guest tools, no driver changes. Then someone adds one line to the scope: "the VMs get new IP addresses on the target". The new datacenter has its own subnets, the old VLANs won't be stretched, and a few hundred VMs need a different address the moment they land.

Nutanix has two tools that move VMs between AHV clusters, and both can be the wrong fit for that line. Nutanix Move, for AHV-to-AHV plans, keeps the source IP configuration or switches the VM to DHCP. It has no option to give a VM a new static address. Nutanix Disaster Recovery can re-IP during a planned failover, but only when both sides meet its requirements, and the source cluster in a migration project is often the one that doesn't.

This post is about the gap between the two: what each tool does with IP addresses, when DR is the better answer, and how to close the gap when it isn't, with a small job you stage inside each VM before cutover. On its first boot on the target, the job notices that it moved, gives the VM its new address, checks that it works, and removes itself. The full kit (Linux, Windows and an Ansible playbook) is at the end.

| Written against | Version |
|---|---|
| Nutanix Move | 6.4 (AHV-to-AHV and ESXi-to-AHV migration guides) |
| Nutanix Disaster Recovery | pc.7.5 guide, with the pc.2024.2 guide for the older version rule |
| Linux guests | NetworkManager (RHEL, Rocky, Oracle Linux), netplan (Ubuntu), ifupdown (Debian) |
| Windows guests | Windows PowerShell 5.1 (Windows Server 2016 and later) |

## What Move Does With IP Addresses

The answer depends on the migration path, and it's easy to read the wrong page of the Move guide.

For **ESXi to AHV**, Move 6.4 can set a new address per VM. In the plan's **Override individual VM Preparation** section, if Move can read the source VM's IP address, you can set **IP Configurations** to **Custom IP** and enter the target IP address and prefix, the gateway and, optionally, DNS. This works only with automatic VM preparation, and Nutanix qualifies it for RHEL 7.0 and later, Windows 10 and 11, and Windows Server 2008 R2, 2012 R2, 2016, 2019 and 2022.

For **AHV to AHV**, the same section offers two choices under **IP Configurations for target VMs**:

- **Retain Source IP Configurations**, the default. It keeps the IPv4 and IPv6 configuration of the source VM. Nutanix describes this as best effort, so check it after the migration.
- **DHCP**. The target VM's IPv4 is set to DHCP and IPv6 is disabled on all interfaces.

There's no Custom IP option on this path. If the target subnet is different, "retain" brings the VM up with an address that doesn't belong on its new VLAN, and "DHCP" gives it whatever the DHCP server hands out, assuming there is one.

Move does have one more hook, a post-migration runbook. But to run it, Move needs SSH on port 22 for Linux VMs or WinRM on port 5985 or 5986 for Windows VMs. A VM that came up with its old address on a new VLAN is exactly the VM nothing can reach, so the runbook can't fix the address it needs in order to connect.

![Which tool can change the IP address during the move](/assets/images/reip_options.png)

*Figure 1: Who can change a VM's IP address during a move. AHV-to-AHV plans in Move can't.*
{: style="text-align: center;"}

## When Nutanix DR Is the Better Answer

If both clusters qualify, use Nutanix DR. A recovery plan maps each source network to a target network and supports **Custom VM IP Mapping**, where you set each VM's address on the recovery side. A planned failover then moves the VM, powers it on at the target and applies the address, with a test failover available first. It's a supported, repeatable path, and it doesn't need anything staged inside the guest beyond Nutanix Guest Tools (NGT).

The pc.7.5 DR guide lists what static IP mapping needs:

- Both clusters on AOS 5.17 or later.
- The VMs have static IP addresses on the primary side.
- NGT 1.5 or later inside each VM.
- At least one empty CD-ROM slot on each VM, so NGT can be mounted at the recovery side.
- The VMs can reach the Controller VM from both sites.
- The recovery plan has VM-level IP mapping configured.

Around that, each site needs a Prism Central with Nutanix Disaster Recovery enabled. For Linux VMs, keeping a static address through failover also needs NetworkManager managing the interface, with `nmcli` 0.9.10.0 or later. DNS server addresses aren't carried over by default. Nutanix points to in-guest scripts for that.

### Why DR often isn't available in a migration

Migration projects are where these requirements break. The source is usually the old cluster: older AOS, an older Prism Central, sometimes no DR licence or no Prism Central at all on that side. Upgrading it to fit DR means a change window on a platform that is about to be retired, and the customer often won't approve one.

Versions matter here, and the rule has changed between guide versions:

- The **pc.2024.2** DR guide recommends the same versions on both sides, but supports cluster-to-cluster replication across Prism Central and AOS versions from N to N-2 minor versions and from N to N+2 minor versions (N-1 and N+1 for LTS releases). A source three releases behind the target was outside that window.
- The **pc.7.5** DR guide says Nutanix supports cluster-to-cluster replication between all supported AOS versions, still recommends running the same version, and tells you to upgrade the cluster with the lower version to match.

Either way, a cluster on a release that is out of support, or a Prism Central that can't be paired with the target, sends you back to the upgrade conversation. Check the End of Life information and the Upgrade Paths tool on the Nutanix portal for your exact versions before you decide.

When the upgrade isn't possible in the project's timeline, Move is the tool, and the re-IP has to come from somewhere else.

## The Idea: Stage Before, Act After

You can't log in to a VM after cutover to change its address. You can before. The VM is still on the source cluster, on its old address, reachable by SSH, WinRM, Ansible or a person with a console. So the work is split in two:

1. **Before cutover**, put a small job inside the VM together with its new address. The job is set to run at every boot.
2. **After cutover**, on the VM's first boot on the target, the job runs, decides that the VM has moved, applies the new address and removes itself.

![The job is staged on the source and acts only on the target](/assets/images/reip_timeline.png)

*Figure 2: Staged on the source while the VM is reachable, active only after Move brings it up on the target.*
{: style="text-align: center;"}

The difficult part is the word "decides". The job runs at every boot, including any reboot of the source VM between staging and cutover. It must change nothing on the source and act reliably on the target. It uses two checks.

### Check 1: did the VM move?

When the job is staged, it records the VM's SMBIOS UUID: `/sys/class/dmi/id/product_uuid` on Linux, `Win32_ComputerSystemProduct.UUID` on Windows. The VM that Move creates on the target cluster is a new VM, with its own UUID. If the UUID at boot matches the recorded one, the VM is still the source VM, and the job exits without touching anything.

Confirm this in your pilot. If a VM migrated by Move reports the same UUID as the source in your environment, this check never fires, and you'd rely on the second check alone.

### Check 2: is the VM still on its old network?

A new UUID alone isn't enough. A clone, or a test migration into the old network, would also have a new UUID. So the job also checks the **old gateway**. If the old gateway still answers, the VM is still on the old network, and the job waits for the next boot instead of changing the address.

"Answers" means either an ICMP reply or a resolved ARP entry. Many gateways drop ping, but a gateway on the same segment still answers ARP, so the job checks `ip neigh` on Linux and `Get-NetNeighbor` on Windows when ping fails.

In a lab where the source and target share one subnet, the old gateway always answers. For that case there's a switch to skip this check (`REQUIRE_OLD_GW_DOWN="no"` on Linux, `-SkipOldGatewayCheck` on Windows). Don't use it in production.

### Then apply, verify, and clean up

Only when both checks pass does the job change the address. Before that, it waits 60 seconds after boot by default, so Move's own first-boot work and the guest's network stack have settled. After applying, it checks that the **new** gateway answers, again by ping or ARP, for up to a minute. If it does, the job writes a done flag and removes itself: the systemd unit is disabled on Linux, and the scheduled task is deleted on Windows. If it doesn't, the job leaves the new address in place, writes the failure to its log and tries again at the next boot.

![What the job decides at every boot](/assets/images/reip_logic.png)

*Figure 3: The decision the job makes at every boot. Every exit before "apply" leaves the VM exactly as it was.*
{: style="text-align: center;"}

## The Kit

| File | What it does |
|---|---|
| `mapping.csv` | One row per VM: old IP and gateway, new IP, prefix, gateway, DNS servers, search domain |
| `inventory.ini` | Ansible inventory. Each host name matches a `vm_name` in mapping.csv |
| `stage_reip.yml` | Stages the job on Linux and Windows VMs from mapping.csv |
| `linux/reip.sh` | The boot-time job for Linux |
| `linux/reip.service` | systemd unit that runs reip.sh at boot until it succeeds |
| `linux/precheck.sh` | Read-only report of the network stack, NICs and UUID |
| `windows/reip.ps1` | The startup job for Windows |
| `windows/Stage-ReIP.ps1` | Stages the job on one Windows VM without Ansible |

Download it here: [nutanix-move-reip-kit.zip](/assets/files/nutanix-move-reip-kit.zip).

### The mapping file

Everything starts from one CSV that the network team can fill in and review:

```text
vm_name,os,old_ip,old_gw,new_ip,new_prefix,new_gw,dns,search,require_old_gw_down
APP-WIN-01,windows,10.10.16.21,10.10.16.1,10.20.30.21,24,10.20.30.1,10.20.1.10 10.20.1.11,corp.local,yes
APP-LNX-01,linux,10.10.16.45,10.10.16.1,10.20.30.45,24,10.20.30.1,10.20.1.10 10.20.1.11,corp.local,yes
```

DNS servers are separated by spaces. Keep this file under change control. It is the source of truth for every address the job will set.

### Linux: one job, three network stacks

Changing an address on Linux depends on which component owns the network configuration, and getting that wrong is the most common reason a Linux re-IP fails. `reip.sh` detects the stack at run time:

| Stack | Typical distributions | What the job does |
|---|---|---|
| NetworkManager | RHEL, Rocky, Oracle Linux 8 and 9 | `nmcli connection modify` on the active connection: manual method, address, gateway, DNS, search domain, then `nmcli connection up` |
| netplan | Ubuntu Server | Moves the existing netplan files to a backup folder, writes one file with the static address, runs `netplan apply` |
| ifupdown | Debian | Backs up `/etc/network/interfaces`, writes a static stanza for the interface, runs `ifup` |

On a NetworkManager system, the change comes down to this:

```bash
nmcli connection modify "$con" \
    ipv4.method manual \
    ipv4.addresses "$NEW_IP/$NEW_PREFIX" \
    ipv4.gateway "$NEW_GW" \
    ipv4.dns "${DNS// /,}" \
    ipv4.dns-search "${SEARCH// /,}" \
    connection.autoconnect yes
nmcli connection up "$con"
```

Three details make it survive the next reboot:

- **cloud-init.** If the VM has cloud-init, its network module can rewrite the network configuration on a later boot. The job writes `/etc/cloud/cloud.cfg.d/99-reip-disable-network-config.cfg` with `network: {config: disabled}`, which is cloud-init's documented way to stop managing the network.
- **Which interface.** The job picks the interface that holds the old IP. If there isn't one, for example because Move set it to DHCP, it takes the first interface that is up. That's why the kit is for single-NIC VMs. A VM with several NICs needs a mapping per interface.
- **Backups.** The original netplan files or interfaces file stay in `/var/lib/reip`, so rolling back is a copy, not a rebuild.

Run `precheck.sh` on every Linux VM before staging. It prints the stack, the NICs, the addresses and the UUID, and flags anything the job can't handle. On a RHEL 9 VM the output looks like this (UUID line left out):

```text
host:      app-lnx-01
os:        Red Hat Enterprise Linux 9.4 (Plow)
nics:      ens3
ipv4:      ens3 10.10.16.45/24
gateway:   10.10.16.1
stack:     NetworkManager 1.46.0
           ens3:connected:System ens3
```

A VM that reports `UNSUPPORTED`, or an interface NetworkManager shows as `unmanaged`, needs attention before its wave, not on the night.

### Windows

`reip.ps1` runs as a scheduled task at startup, as SYSTEM, so it doesn't depend on anyone logging in. On the target it:

1. Waits 60 seconds.
2. Finds the adapter that holds the old IP, or the first adapter that is up.
3. Disables DHCP on that adapter and removes its old IPv4 addresses and default route.
4. Sets the new address and gateway with `New-NetIPAddress`.
5. Sets the DNS servers and the connection-specific suffix.
6. Checks the new gateway, then runs `Register-DnsClient` so the VM's record in AD-integrated DNS points at the new address.
7. Writes `done.flag` and deletes its own task.

Everything goes to `C:\ProgramData\ReIP\reip.log`.

## Staging a Wave

### With Ansible

From a machine that can reach the source VMs on their current addresses:

```bash
pip install ansible        # the full package includes community.general and ansible.windows
ansible-playbook -i inventory.ini stage_reip.yml --tags precheck
ansible-playbook -i inventory.ini stage_reip.yml
```

The first run only reports the Linux network stacks. The second reads mapping.csv, records each VM's UUID, writes its configuration, installs the job and enables it. Windows VMs are reached over WinRM, Linux VMs over SSH. Pass credentials with `-e` or Ansible Vault, never in the inventory file.

### By hand

For a handful of VMs, or where Ansible isn't allowed, the README in the kit has the manual steps. On Linux it's four commands as root plus one config file. On Windows it's one script, run elevated:

```powershell
.\Stage-ReIP.ps1 -OldIP 10.10.16.21 -OldGateway 10.10.16.1 `
    -NewIP 10.20.30.21 -NewPrefix 24 -NewGateway 10.20.30.1 `
    -Dns 10.20.1.10,10.20.1.11 -Search corp.local
```

### When to stage

Stage each wave shortly before its cutover, for example the afternoon before an evening window. Staging weeks early is safe, because the job does nothing on the source, but the mapping can go stale in the meantime. If a VM's address plan changes after staging, run the staging again. It overwrites the configuration and re-arms the job.

In the Move plan, leave **IP Configurations** on **Retain Source IP Configurations**. The job doesn't depend on Move's choice: it finds the interface either by its old IP or as the first one that is up.

## The Wave Runbook

| When | Step | Check |
|---|---|---|
| Days before | Fill mapping.csv for the wave. Network team reviews it | New IPs free, gateways and VLANs ready on the target |
| Day before | `--tags precheck` on Linux VMs | No `UNSUPPORTED`, no unmanaged interfaces, one NIC each |
| Hours before | Stage the job | Ansible run clean. Spot-check a config file on two VMs |
| Cutover | Move cutover as usual | VMs power on at the target |
| First minutes | Read the job log on each VM through the Prism console | `SUCCESS` line with the new address |
| After | DNS records, application configs, firewall rules | Applications answer on the new addresses |
| If a VM fails | Read the log, fix the cause (gateway, VLAN, NIC), reboot the VM | The job retries at each boot until it succeeds |

Rolling back a cutover is safe too. If you power the source VM on again, its UUID is the one the job recorded, so the job exits and the VM keeps its old address.

## Pilot Before the First Wave

Run a pilot on one VM of each operating system and network stack before any real wave, and check these specifically:

- **The UUID changes.** Compare `product_uuid` (Linux) or `Win32_ComputerSystemProduct.UUID` (Windows) on the source and on the migrated VM.
- **Move and the job don't collide.** Move does its own first-boot work on the target. Check in the log that the job applied its address after that work had finished, and raise the wait time if not.
- **The new gateway answers ping or ARP.** If neither works, the job reports a failure even though the address was applied.
- **Nothing else depends on the old address.** Application configuration files, hosts files, firewall rules and load balancer pools aren't touched by the job.
- **DNS.** The Windows job re-registers the VM in DNS. Most Linux servers don't register their own record, so update DNS from the mapping file or add an `nsupdate` step for your environment.

## Limits

- **IPv4 only, one NIC per VM.** Extending it means a mapping per interface.
- **Supported stacks only.** NetworkManager, netplan with systemd-networkd, and ifupdown. Others, such as SUSE's wicked, need their own branch in `reip.sh`.
- **It's your automation.** Nutanix supports Move and DR. This kit isn't a Nutanix product, so test it, keep it under change control, and keep the logs.

## Wrapping Up

When both clusters qualify for Nutanix DR, use a recovery plan with Custom VM IP Mapping. It's the supported way to move a VM and change its address in one step, and it can be tested before the real failover. When the source cluster can't be part of a DR pair and the project can't wait for an upgrade, Move still does the migration, and the only missing piece is the address.

That piece is small if you place it before the cutover rather than after. Stage a job while the VM is still reachable, let it prove to itself that it moved, apply the address, verify it and remove itself. Pilot it once per operating system, and the re-IP stops being a manual console session per VM on cutover night.
