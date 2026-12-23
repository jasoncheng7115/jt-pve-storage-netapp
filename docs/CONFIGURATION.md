# Configuration Reference - NetApp ONTAP Storage Plugin

## Disclaimer

> **WARNING: This is a newly developed project. Use at your own risk.**
>
> - **iSCSI protocol has been tested but not extensively in production environments**
> - **FC (Fibre Channel) protocol has NOT been fully verified**
> - Always test thoroughly in a non-production environment before deployment
> - See README.md for full disclaimer and known limitations

## Overview

This document provides detailed information about all configuration options available for the NetApp ONTAP storage plugin.

## Adding Storage

### Via CLI (Recommended)

```bash
pvesm add netappontap <storage-id> [OPTIONS]
```

### Via storage.cfg

Edit `/etc/pve/storage.cfg`:

```ini
netappontap: <storage-id>
    <option> <value>
    ...
```

## Required Options

### ontap-portal

**Type:** string
**Required:** Yes
**Description:** ONTAP cluster or SVM management IP address or hostname

```bash
--ontap-portal 192.168.1.100
--ontap-portal ontap.example.com
```

**Notes:**
- Use the management LIF IP address
- For SVM-scoped users, use the SVM management LIF
- HTTPS is always used (port 443)

**Important -- do NOT point this at a node management LIF.**

Use the **cluster** management LIF (or the SVM management LIF for SVM-scoped
users). Both of those migrate to a surviving node during a controller takeover.
A **node** management LIF does not: it belongs to one specific controller and
goes offline with it.

The consequence is easy to miss, because the data path is unaffected:

| `ontap-portal` points at | During a controller takeover |
|---|---|
| Cluster / SVM management LIF | LIF migrates. API unreachable for a few seconds, then recovers. |
| Node management LIF of the surviving node | No impact. |
| Node management LIF of the failed node | **API unreachable until giveback.** Multipath has already failed I/O over, so running VMs keep working -- but Proxmox VE marks the storage `inactive`, and new operations (create/delete/snapshot/resize) fail for the whole outage. |

Verify which kind you are using:

```bash
# On ONTAP -- the cluster management LIF has role/service-policy "cluster-mgmt"
network interface show -role cluster-mgmt
network interface show -vserver <svm> -service-policy *management*
```

### ontap-svm

**Type:** string
**Required:** Yes
**Description:** Storage Virtual Machine (Vserver) name

```bash
--ontap-svm svm0
--ontap-svm vs_prod
```

**Notes:**
- Must be an existing SVM with iSCSI service enabled
- The API user must have access to this SVM

### ontap-aggregate

**Type:** string
**Required:** Yes
**Description:** Aggregate name for volume creation

```bash
--ontap-aggregate aggr1
--ontap-aggregate aggr_ssd_01
```

**Notes:**
- Must be an existing aggregate with available space
- All volumes created by this storage will use this aggregate
- Choose appropriate aggregate based on performance requirements

### ontap-username

**Type:** string
**Required:** Yes
**Description:** ONTAP API username

```bash
--ontap-username pveadmin
--ontap-username admin
```

**Notes:**
- Recommend using a dedicated user with minimum required permissions
- See [ONTAP User Setup](#ontap-user-setup) section below

### ontap-password

**Type:** string
**Required:** Yes
**Description:** ONTAP API password

```bash
--ontap-password 'YourSecurePassword'
```

**Notes:**
- Use single quotes to prevent shell expansion of special characters
- Since 0.2.28 the password is stored in `/etc/pve/priv/storage/<storeid>.pw` (mode `0600`, root-only), **not** in `/etc/pve/storage.cfg`. See [Credential handling](#credential-handling).
- It can be changed at any time with `pvesm set <storeid> --ontap-password '<new>'`. Before 0.2.28 the property was `fixed`, which made it unchangeable.

## Optional Options

### ontap-protocol

**Type:** enum (iscsi, fc)
**Default:** iscsi
**Description:** SAN transport protocol

```bash
--ontap-protocol iscsi   # iSCSI over Ethernet (default)
--ontap-protocol fc      # Fibre Channel
```

**iSCSI mode:**
- Requires iSCSI initiator (open-iscsi)
- Automatic target discovery and login
- Uses IQN for initiator identification

**FC mode:**
- Requires FC HBA (Fibre Channel Host Bus Adapter)
- Automatic WWPN discovery from FC HBA
- Uses WWPN for initiator identification
- No target login required (FC fabric handles connectivity)

**Notes:**
- Both protocols use the same multipath configuration
- Both protocols use WWID for device identification
- `ontap-portal` is still required for API access in FC mode

### ontap-ssl-verify

**Type:** boolean (0 or 1)
**Default:** 1
**Description:** Verify ONTAP SSL certificate

```bash
--ontap-ssl-verify 0   # Disable verification
--ontap-ssl-verify 1   # Enable verification (default)
```

**Notes:**
- Set to 0 for self-signed certificates
- For production, use valid certificates and keep verification enabled

### ontap-thin

**Type:** boolean (0 or 1)
**Default:** 1
**Description:** Use thin provisioning for volumes and LUNs

```bash
--ontap-thin 1   # Thin provisioning (default)
--ontap-thin 0   # Thick provisioning
```

**Thin provisioning benefits:**
- Space-efficient - only uses space for actual data
- Faster volume creation
- Enables overcommitment

**Thick provisioning benefits:**
- Guaranteed space allocation
- Predictable performance
- No risk of space exhaustion

### ontap-igroup-mode

**Type:** enum (per-node, shared)
**Default:** per-node
**Description:** igroup management mode

```bash
--ontap-igroup-mode per-node   # One igroup per PVE node (default)
--ontap-igroup-mode shared     # Single shared igroup for all nodes
```

**per-node mode:**
- Creates igroup: `pve_{cluster}_{nodename}`
- Each PVE node has its own initiator group
- More granular access control
- Recommended for production environments

**shared mode:**
- Creates igroup: `pve_{cluster}_shared`
- All PVE nodes share one initiator group
- Simpler management
- All nodes must be trusted

### ontap-cluster-name

**Type:** string
**Default:** pve
**Description:** Cluster name used in igroup naming

```bash
--ontap-cluster-name production
--ontap-cluster-name lab
```

**Notes:**
- Used to create unique igroup names: `pve_{cluster}_{node}`
- Useful when multiple PVE clusters share same ONTAP
- Must be alphanumeric with underscores only

### ontap-device-timeout

**Type:** integer
**Default:** 60
**Description:** Timeout in seconds for device discovery after LUN mapping

```bash
--ontap-device-timeout 60    # Default: 60 seconds
--ontap-device-timeout 120   # Increase for slow storage networks
```

**Notes:**
- The plugin waits for the device to appear after mapping a LUN
- If timeout is exceeded, operation fails with "Device did not appear" error
- Increase this value for networks with high latency
- Lower values may be useful for development/testing

### ontap-portal-probe-timeout

**Type:** integer (0-30)
**Default:** 2
**Description:** Timeout (seconds) for the TCP pre-check that skips unreachable iSCSI portals before `iscsiadm` discovery/login. Set to `0` to disable the pre-check (legacy behaviour).

```bash
--ontap-portal-probe-timeout 2   # Default
--ontap-portal-probe-timeout 0   # Disable (only on very high-latency fabrics)
```

**Notes:**
- Without it, an unreachable LIF would cost up to 30s discovery + 60s login each, stalling `activate_storage`/`status`.
- Raise on high-latency or congested storage networks.

### ontap-status-timeout

**Type:** integer (1-30)
**Default:** 5
**Description:** Per-call ONTAP REST timeout used ONLY by the pvestatd health path (`activate_storage`/`status`), with no retry. Keeps a degraded ONTAP (e.g. one controller offline during an ONTAP/firmware upgrade) from stalling pvestatd and dragging sibling netappontap storages on the same node into `inactive`.

```bash
--ontap-status-timeout 5    # Default
--ontap-status-timeout 10   # More tolerance for a slow-but-healthy ONTAP
```

**Notes:**
- The data path (alloc/free/clone) is unaffected and keeps its resilient longer timeout + retries. The next pvestatd poll (~10s) is the retry, so dropping per-call retries here loses nothing.
- On a heavily-loaded but healthy ONTAP whose metadata queries occasionally exceed this value, the storage may briefly show `inactive` and recover on the next poll. **Running VMs are not affected** (their devices stay mapped). Raise this value if you see such flapping.

### ontap-activate-deadline

**Type:** integer (5-120)
**Default:** 30
**Description:** Wall-clock budget (seconds) for the iSCSI discover/login loop in `activate_storage`. Once spent AND at least one portal is already logged in, the remaining portals are deferred to a later activation. Bounds the cumulative iSCSI login time so a single reachable-but-hanging portal cannot stall pvestatd.

```bash
--ontap-activate-deadline 30   # Default
--ontap-activate-deadline 60   # High-latency fabrics with many LIFs
```

**Notes:**
- An in-progress login is never interrupted, and the loop never skips while zero paths are up (it must obtain at least one path or fail honestly) — so it cannot mark a slow-but-reachable storage inactive.
- Skipped portals are picked up on a later activation; multipath redundancy self-heals.

### ontap-inuse-io-check

**Type:** boolean
**Default:** 1 (enabled)
**Description:** Before deleting a volume whose device is **not** mapped on this node, ask ONTAP whether the LUN is transferring data, and refuse the delete if it is.

```bash
--ontap-inuse-io-check 1   # Default
--ontap-inuse-io-check 0   # Disable the cross-node check
```

**Why this exists:** the host-side in-use check (mounts, swap, sysfs holders, and open file descriptors via `fuser`) only covers the node it runs on. On shared SAN storage the guest using a LUN may be running on a **different** node, and on the node servicing a `pvesm free` the LUN may not be mapped at all -- so there is nothing local to inspect. That path is otherwise unguarded: `DELETE /nodes/{node}/storage/{storage}/content/{volume}`, i.e. the **Remove** button in the storage content view and `pvesm free`, performs a permission check and then deletes. Proxmox VE itself only protects base volumes there.

**Notes:**
- The check is **one-directional**: observed I/O refuses the delete; the absence of I/O never blocks one. An idle guest produces no I/O, so this can never turn into a false block — and importantly it cannot break `qm destroy`, which frees volumes while the guest config still references them.
- The verdict rests on **bytes transferred**, not operation counts. `multipathd` issues TEST UNIT READY on every mapped LUN continuously; that moves no data, but counting operations would make an idle LUN look busy.
- ONTAP's counters lag by up to one statistics interval, so a disk whose guest was **just** stopped can still read as active for a few seconds. Simply retry.
- It costs a few seconds, and only on the ambiguous path — if the device is mapped on this node, the host-side check is authoritative and is used instead.

### ontap-delete-deadline

**Type:** integer (60-1800)
**Default:** 300
**Description:** Wall-clock budget for the volume-delete retry loop in `free_image`.

```bash
--ontap-delete-deadline 300   # Default
--ontap-delete-deadline 600   # ONTAP that is legitimately slow to delete volumes
```

**Notes:**
- `free_image` runs inside Proxmox VE's **cluster-wide** storage lock, so time spent here blocks allocate/free for this storage on **every** node.
- One ONTAP volume delete can take ~240 s on its own (60 s HTTP × 2 retries plus a 120 s job wait), so the five retry attempts could otherwise hold that lock for around 20 minutes.
- Exceeding the budget fails with a message pointing at `volume clone show` and `volume recovery-queue show`, instead of continuing to hold the lock.

### ontap-purge-recovery-queue

**Type:** boolean
**Default:** 1 (enabled)
**Description:** Allow the plugin to purge its **own** already-deleted FlexClones from ONTAP's volume recovery queue when they block a snapshot or volume delete.

```bash
--ontap-purge-recovery-queue 1   # Default
--ontap-purge-recovery-queue 0   # Never touch the recovery queue; error out instead
```

**Why this exists:** ONTAP retains deleted volumes in a volume recovery queue (on by default; retention is per-SVM via `vserver modify -volume-delete-retention-hours`, default 12 hours). A deleted FlexClone in that queue **still counts as a clone of its parent**, which makes:

- deleting the parent's snapshot fail with `Snapshot ... has not expired or is locked`
- deleting the parent volume fail with `it has one or more clones`

...for the remainder of the retention window, with an error that never mentions the queue. In practice: destroy a linked-clone VM, then try to delete the source snapshot and it fails for up to 12 hours for no visible reason.

**Notes:**
- Purging is **narrowly scoped**. An entry is removed only when ONTAP reports it as a clone of the volume being operated on, it is no longer a live volume, it is present in the recovery queue, and its name matches the plugin's own scheme (`pve_*_<id>` or `tmpclone_pve_*_<id>`). A **live** clone is reported for you to resolve, never purged. A clone you created yourself is never touched.
- Only entries actively blocking the delete you just requested are purged, so the recovery queue's protection is preserved everywhere else. Every purge is logged.
- With `0`, you get an actionable error naming the queued volume and the command to clear it yourself:
  ```
  volume recovery-queue purge -vserver <svm> -volume <name>
  ```
- To inspect the queue: `volume recovery-queue show` on the ONTAP CLI.

### target

**Type:** string (the SVM's iSCSI target IQN)
**Default:** not set
**Since:** 0.2.33. Only meaningful for `ontap-protocol iscsi`.
**Description:** Tells Proxmox VE 9.3's SAN view (**Node > SAN**) that the LUNs behind this target belong to this storage. That view can wipe a LUN or create a volume group on it, and it decides whether a LUN is in use by checking LVM volume groups, the `target` of each storage, NVMe-oF subsystems and LVM base volumes. Otherwise it only checks whether a process on **that node** holds the LUN open for writing. There is no way for a third-party plugin to claim its LUNs. The same check is the only guard on every operation that creates a volume group on a SAN LUN: adding an LVM storage with a base LUN (**Datacenter > Storage > Add > Add Shared LVM**, or `pvesm add lvm --base`), **Node > Disks > LVM** and **LVM-Thin > Create**, and Ceph OSD creation. Pointed at the SVM's target, the Add Shared LVM list contains every VM disk of this storage. With `target` set they are refused: `cannot use '<device>' - storage '<storeid>' serves images from this target` (adding an LVM storage stops earlier with `storage '<storeid>' serves disk images from this target`). Without `target`, they offer:

- the disk of every stopped guest on this storage, and
- the disk of a **running** guest on every node other than the one it runs on, because in `per-node` igroup mode every LUN is mapped to every node.

With `target` set, the view refuses to wipe these LUNs or put a volume group on them, and shows this storage as their owner.

```bash
# The IQN to use is the SVM's iSCSI target name:
iscsiadm -m session            # on a node, or on ONTAP: vserver iscsi show -vserver <svm>
pvesm set <storeid> --target iqn.1992-08.com.netapp:sn.<serial>:vs.<n>
```

> **Set `target` only after every node in the cluster runs 0.2.33 or later.** `storage.cfg` is cluster-wide, and a plugin older than 0.2.33 does not know the property. A node still running one keeps the storage working, but prints `unable to parse value of 'target': unexpected property 'target'` every time it reads the configuration, including in the output of `pvesm` and `qm`. **If that node writes `storage.cfg` (a `pvesm set` or a GUI edit of any storage), it drops `target` without a word, and the protection is gone on every node at once.** The daily check described below reports the missing value again on the upgraded nodes.

**Notes:**
- `target` is the property of Proxmox VE's own iSCSI storage type. This plugin uses it under the same name because the SAN view reads exactly that name. No other part of Proxmox VE reads it for a storage of this type.
- It does not affect how the plugin logs in or maps LUNs, which always uses the target name reported by ONTAP.
- Once a day per node, the plugin compares it with the SVM's target name. A wrong value, or a missing value on a Proxmox VE that has the SAN view, is logged (syslog tag `pve-storage-netapp`) together with the exact `pvesm set` command. On Proxmox VE 9.0 to 9.2 a missing value is not reported, since those versions have no SAN view.
- **FC:** an FC LUN has no target IQN, and the SAN view cannot be told about FC LUNs at all. Do not wipe NETAPP LUNs from the SAN view on an FC storage. See the Troubleshooting guide.

### Credential handling

**Since 0.2.28** the ONTAP API password is stored in `/etc/pve/priv/storage/<storeid>.pw` (mode `0600`, owner `root`), separate from the rest of the storage definition. This is the same location and mechanism Proxmox VE's own PBS and CIFS plugins use.

Before 0.2.28 it was stored inline in `/etc/pve/storage.cfg`, which is mode `0640`, owner `root:www-data` — readable by `pveproxy`.

#### Upgrading from a version before 0.2.28

**Nothing breaks and no action is required.** The plugin prefers the priv file and falls back to the inline value, so an existing storage keeps working unchanged, on upgraded and not-yet-upgraded nodes alike.

To actually move the secret out of `storage.cfg`, run this **after every node in the cluster is running 0.2.28 or later**:

```bash
pvesm set <storeid> --ontap-password '<password>'
```

It writes the priv file and removes the cleartext from `storage.cfg` in one step.

> **Do not run it during a rolling upgrade.** `/etc/pve/storage.cfg` and `/etc/pve/priv` are both cluster-wide, so removing the cleartext takes effect on every node at once — and a node still running an older plugin reads only the inline value, so that storage would stop working there until it is upgraded.

There is deliberately no automatic migration, for the same reason.

If you later downgrade below 0.2.28, add `ontap-password` back into `/etc/pve/storage.cfg` by hand (the value is in `/etc/pve/priv/storage/<storeid>.pw`) — older code does not know about the priv file.

**Use a dedicated ONTAP account for the plugin**, rather than the cluster `admin` account:

```
security login create -user-or-group-name pve-plugin -application http \
    -authentication-method password -role vsadmin -vserver <svm>
```

**Notes:**
- Scope the account to the **SVM** the plugin uses, not the whole cluster. The plugin only needs to manage volumes, LUNs, igroups and snapshots inside that SVM.
- Restrict who holds `Datastore.Allocate` on this storage in Proxmox VE — that permission is what allows reading the storage configuration back through the API.
- Rotate the credential by updating it on ONTAP and then `pvesm set <storeid> --ontap-password '<new>'`. Since 0.2.28 the API client cache keys on the password, so the new one is used on the very next call rather than after the 5-minute cache TTL.

## Standard PVE Options

### content

**Type:** content type list
**Default:** images
**Description:** Allowed content types

```bash
--content images           # VM disk images only
--content images,rootdir   # VM disks and container rootfs
```

**Supported content types:**
- `images` - VM disk images (QEMU)
- `rootdir` - Container root directories (LXC)

**Not supported:**
- `iso` - ISO images (block storage cannot store files)
- `vztmpl` - Container templates
- `backup` - Backup files

### shared

**Type:** boolean (0 or 1)
**Default:** 0
**Description:** Mark storage as shared across cluster nodes

```bash
--shared 1   # Shared storage (recommended)
--shared 0   # Local storage
```

**Notes:**
- Should always be 1 for iSCSI SAN storage
- Required for live migration between nodes

### nodes

**Type:** node list
**Default:** all nodes
**Description:** Restrict storage to specific nodes

```bash
--nodes pve1,pve2      # Only available on pve1 and pve2
--nodes pve1           # Only available on pve1
```

### disable

**Type:** boolean (0 or 1)
**Default:** 0
**Description:** Disable the storage

```bash
--disable 1   # Storage disabled
--disable 0   # Storage enabled (default)
```

## Complete Example

### Minimal Configuration

```bash
pvesm add netappontap netapp1 \
    --ontap-portal 192.168.1.100 \
    --ontap-svm svm0 \
    --ontap-aggregate aggr1 \
    --ontap-username pveadmin \
    --ontap-password 'Password123' \
    --content images \
    --shared 1
```

### Full Configuration

```bash
pvesm add netappontap netapp-prod \
    --ontap-portal ontap-mgmt.example.com \
    --ontap-svm vs_production \
    --ontap-aggregate aggr_ssd_01 \
    --ontap-username pve_api_user \
    --ontap-password 'ComplexP@ssw0rd!' \
    --ontap-ssl-verify 1 \
    --ontap-thin 1 \
    --ontap-igroup-mode per-node \
    --ontap-cluster-name prod \
    --content images \
    --shared 1 \
    --nodes pve1,pve2,pve3
```

### storage.cfg Format

```ini
netappontap: netapp-prod
    ontap-portal ontap-mgmt.example.com
    ontap-svm vs_production
    ontap-aggregate aggr_ssd_01
    ontap-username pve_api_user
    ontap-password ComplexP@ssw0rd!
    ontap-ssl-verify 1
    ontap-thin 1
    ontap-igroup-mode per-node
    ontap-cluster-name prod
    content images
    shared 1
    nodes pve1,pve2,pve3
```

## ONTAP User Setup

### Option A: Cluster-Level Account (Recommended)

Use this if your SVM doesn't have a dedicated management LIF:

```bash
# Create user at cluster level with admin role
security login create -user-or-group-name pveadmin \
    -application http \
    -authmethod password \
    -role admin
```

**Pros:**
- Simple setup
- Works with cluster management LIF
- No need for SVM management LIF

**Cons:**
- Broad permissions (admin role)

### Option B: SVM-Level Account (More Restricted)

Use this if your SVM has its own management LIF:

```bash
# Create custom role with minimum permissions
security login role create -vserver svm0 -role pve_storage \
    -cmddirname "volume" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "lun" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "igroup" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "snapshot" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "vserver iscsi" -access readonly

# Create user with the custom role
security login create -vserver svm0 \
    -user-or-group-name pveadmin \
    -application http \
    -authmethod password \
    -role pve_storage
```

**Pros:**
- Minimum required permissions
- Limited to specific SVM

**Cons:**
- Requires SVM management LIF (separate from data LIF)
- More complex setup

### Important: Management LIF Requirement

| Account Level | Management LIF Required | Notes |
|---------------|------------------------|-------|
| Cluster | Cluster management LIF | Usually exists (e.g., 192.168.1.194) |
| SVM | SVM management LIF | Often not configured; data LIF won't work |

**Common Issue:** If you create an SVM-level account but your SVM only has a data LIF, authentication will fail with "User is not authorized". Use cluster-level account instead.

### Verify Permissions

```bash
# For cluster-level account
security login show -user-or-group-name pveadmin

# For SVM-level account
security login role show -vserver svm0 -role pve_storage
security login show -vserver svm0 -user-or-group-name pveadmin
```

## Modifying Configuration

### Update Options

```bash
# Change aggregate
pvesm set netapp1 --ontap-aggregate aggr2

# Change password
pvesm set netapp1 --ontap-password 'NewPassword'

# Disable SSL verification
pvesm set netapp1 --ontap-ssl-verify 0
```

### Remove Options

```bash
# Remove node restriction
pvesm set netapp1 --delete nodes
```

### View Configuration

```bash
# Show storage configuration
pvesm config netapp1

# Show all storages
cat /etc/pve/storage.cfg
```

## Troubleshooting Configuration

### Test ONTAP Connectivity

```bash
# Test API access
curl -k -u pveadmin:password https://192.168.1.100/api/cluster

# Expected: JSON response with cluster info
```

### Check Storage Status

```bash
# Check storage status
pvesm status

# Check specific storage
pvesm status -storage netapp1
```

### Validate Configuration

```bash
# Try to activate storage
pvesm set netapp1 --disable 0

# Check for errors
journalctl -xeu pvedaemon | tail -50
```

## Template Support (v0.1.5+)

### How Templates Work

When converting a VM to template (`qm template <vmid>`):

1. Plugin creates `__pve_base__` snapshot on the ONTAP volume
2. PVE renames disk from `vm-XXX-disk-X` to `base-XXX-disk-X`
3. ONTAP FlexVol name stays the same (both names map to same volume)
4. The `__pve_base__` snapshot serves as:
   - Template marker (detected by `list_images`)
   - Base point for FlexClone linked clones

### Template Detection

`pvesm list` shows template volumes with `base-` prefix:

```
Volid                   Format  Type            Size VMID
netapp1:base-107-disk-0 raw     images    1073741824 107   # Template
netapp1:vm-100-disk-0   raw     images    1073741824 100   # Regular VM
```

### Linked Clone from Template

```bash
# Create linked clone from template 107
qm clone 107 200 --name "my-clone" --full 0
```

The clone uses NetApp FlexClone:
- Instant creation (no data copy)
- Space-efficient (shares blocks with parent)
- Independent snapshots

### Fixing Pre-v0.1.5 Templates

Templates created before v0.1.5 need manual fix:

```bash
# 1. Get the storage settings, and the password (0.2.28+ keeps it separately)
grep -A10 "netappontap:" /etc/pve/storage.cfg
cat /etc/pve/priv/storage/<storeid>.pw     # pre-0.2.28: the password is in storage.cfg

# 2. Create __pve_base__ snapshot (replace with your values)
perl -e '
use lib "/usr/share/perl5";
use PVE::Storage::Custom::NetAppONTAP::API;
my $api = PVE::Storage::Custom::NetAppONTAP::API->new(
    host => "YOUR_ONTAP_IP",
    username => "YOUR_USER",
    password => "YOUR_PASSWORD",
    svm => "YOUR_SVM",
    ssl_verify => 0,
);
$api->snapshot_create("pve_STORAGEID_VMID_disk0", "__pve_base__");
'

# 3. Update VM config to use base- prefix
sed -i 's/vm-107-disk-0/base-107-disk-0/g' /etc/pve/qemu-server/107.conf
```

## Security Considerations

### 1. Password Storage

Since 0.2.28 the password is stored in `/etc/pve/priv/storage/<storeid>.pw`, not in `/etc/pve/storage.cfg`. Proxmox VE's own plugins that authenticate against an external service (PBS, CIFS) do the same.

**File Permissions:**
```
-rw------- root      /etc/pve/priv/storage/<storeid>.pw   (mode 0600)
-rw-r----- root www-data /etc/pve/storage.cfg              (mode 0640)
```

| User/Group | Access to the password file | Reason |
|------------|------------------------------|--------|
| root | Read/Write | System administrator |
| www-data | **No access** | `pveproxy` does not need it — every storage API endpoint that reaches a plugin is `protected`, so it runs as root in `pvedaemon` |
| Other users | No access | Protected by file permissions |
| Cluster nodes | Read (as root) | Replicated via pmxcfs, like the rest of `/etc/pve/priv` |

Storages created before 0.2.28 keep the password inline in `storage.cfg` until they are migrated — see [Credential handling](#credential-handling).

**Risk Assessment:**
- The password is no longer exposed to the `www-data` group, so a compromise of `pveproxy` alone does not disclose it
- Users who can read `/etc/pve/priv` (root, cluster admins) already have full system privileges
- The ONTAP API account should have limited permissions, minimizing impact if compromised

**Additional Hardening (Optional):**

1. **IP Restriction on ONTAP:**
   ```bash
   # On ONTAP CLI - restrict API user to specific IPs
   security login create -vserver svm0 \
       -user-or-group-name pveadmin \
       -application http \
       -authmethod password \
       -role pve_storage \
       -second-authentication-method none

   # Add IP-based access policy (requires ONTAP 9.10+)
   vserver services web access-log config modify \
       -vserver svm0 -access-log-policy <policy>
   ```

2. **Network Segmentation:**
   - Place ONTAP management LIF on isolated management VLAN
   - Use firewall rules to allow only PVE nodes to reach port 443

3. **Regular Password Rotation:**
   ```bash
   # Update password on ONTAP
   security login password -username pveadmin -vserver svm0

   # Update password in PVE
   pvesm set netapp1 --ontap-password 'NewPassword'
   ```

4. **Monitoring:**
   - Enable ONTAP audit logging for API access
   - Monitor for unusual API activity

### 2. SSL/TLS

- HTTPS is always used (enforced by plugin)
- Enable SSL verification for production environments
- Use valid certificates when possible

```bash
# Enable SSL verification (recommended for production)
pvesm set netapp1 --ontap-ssl-verify 1

# Disable for self-signed certificates (development/lab only)
pvesm set netapp1 --ontap-ssl-verify 0
```

**Warning:** When `ontap-ssl-verify` is disabled, the plugin logs a warning message.

### 3. API User Permissions

**Recommended: Create dedicated role with minimum permissions**

```bash
# On ONTAP CLI - Create custom role
security login role create -vserver svm0 -role pve_storage \
    -cmddirname "volume" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "lun" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "igroup" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "snapshot" -access all

security login role create -vserver svm0 -role pve_storage \
    -cmddirname "vserver iscsi" -access readonly

# Create user with the custom role
security login create -vserver svm0 \
    -user-or-group-name pveadmin \
    -application http \
    -authmethod password \
    -role pve_storage
```

**Note on Account Level:**
- **SVM-level account**: Requires SVM management LIF (separate from data LIF)
- **Cluster-level account**: Can use cluster management LIF, but may have broader access
- If your SVM doesn't have a management LIF, use cluster-level account with appropriate role

**Built-in Roles Reference:**

| Role | Level | Permissions |
|------|-------|-------------|
| admin | Cluster | Full access (avoid if possible) |
| vsadmin-volume | SVM | Volume/LUN/Snapshot operations (recommended) |
| vsadmin | SVM | Full SVM administration |
| readonly | Both | Read-only access (insufficient for this plugin) |

### 4. Network Security

- Use dedicated management network for ONTAP API access
- Separate iSCSI/FC data network from management network
- Consider firewall rules:

```bash
# Example: Allow only PVE nodes to reach ONTAP API
iptables -A OUTPUT -d <ontap-mgmt-ip> -p tcp --dport 443 -j ACCEPT
```

**Network Architecture Example:**
```
┌─────────────┐     Management Network (VLAN 10)      ┌─────────────┐
│   PVE Node  │──────────── 192.168.1.0/24 ──────────│ ONTAP Mgmt  │
│  (pc-pve1)  │                                       │    LIF      │
└─────────────┘                                       └─────────────┘
       │
       │            iSCSI/FC Data Network (VLAN 20)
       └─────────────── 10.0.0.0/24 ──────────────────┌─────────────┐
                                                      │ ONTAP Data  │
                                                      │    LIF      │
                                                      └─────────────┘
```

---

## Multipath Configuration

### Automatic Configuration (New Installations)

When this plugin is installed on a system **without** existing NetApp multipath configuration, it automatically adds a safe default configuration to `/etc/multipath.conf`. No manual action is needed.

### Existing Multipath Configuration (Manual Setup)

If you already have NetApp multipath configuration in `/etc/multipath.conf` (e.g., from a previous manual iSCSI setup), the plugin will **not** modify it. You will see a warning during installation if your settings need updating.

### Critical Settings

The following multipath settings directly affect system stability. Incorrect values can cause the **entire PVE node to become unresponsive** when a NetApp LUN is deleted or becomes unavailable.

#### no_path_retry (CRITICAL)

Controls what happens when **all** paths to a LUN fail (e.g., LUN deleted, network down, ONTAP failover).

| Value | Behavior | Risk |
|-------|----------|------|
| `queue` | I/O queued **indefinitely** | **DANGEROUS** - Any process accessing the device hangs forever. PVE node becomes unresponsive. Cannot be killed with `kill -9`. Only reboot recovers. |
| `30` | I/O queued for ~150 seconds, then fails | **Recommended** - Allows time for ONTAP failover recovery while preventing permanent hangs. |
| `fail` | I/O fails immediately | Too aggressive - normal failovers will cause unnecessary errors. |

**Recommended:** `no_path_retry 30`

If your current config uses `no_path_retry queue` or has `features "... queue_if_no_path ..."`, change it:

```
# BEFORE (dangerous):
no_path_retry           queue
features "3 queue_if_no_path pg_init_retries 50"

# AFTER (safe):
no_path_retry           30
features "2 pg_init_retries 50"
```

#### dev_loss_tmo

Controls how long the kernel keeps a SCSI device after the transport (iSCSI session) reports it lost.

| Value | Behavior | Risk |
|-------|----------|------|
| `infinity` | Device kept **forever** | **DANGEROUS** - Stale SCSI devices for deleted LUNs are never removed. Generates I/O errors indefinitely. |
| `60` | Device removed after 60 seconds | **Recommended** - Gives enough time for transient failures while cleaning up dead devices. |

**Recommended:** `dev_loss_tmo 60`

#### fast_io_fail_tmo

Controls how quickly a path is marked as failed when the transport reports an error.

**Recommended:** `fast_io_fail_tmo 5`

### Recommended multipath.conf for NetApp

```
devices {
    device {
        vendor "NETAPP"
        product "LUN C-Mode"
        path_grouping_policy group_by_prio
        path_selector "queue-length 0"
        path_checker tur
        features "2 pg_init_retries 50"
        no_path_retry 30
        hardware_handler "1 alua"
        prio alua
        failback immediate
        rr_weight uniform
        rr_min_io_rq 1
        fast_io_fail_tmo 5
        dev_loss_tmo 60
    }
}
```

### Why queue_if_no_path is Dangerous

When a LUN is deleted from ONTAP while PVE still has active iSCSI sessions:

1. ONTAP removes the LUN, but the host still has SCSI device entries
2. Any process that touches the stale device triggers an I/O request
3. With `queue_if_no_path`, the kernel queues the I/O **forever**
4. The process enters uninterruptible sleep (D state) -- cannot be killed
5. PVE periodically polls storage status, hitting the stale device
6. PVE daemon enters D state -- the entire node becomes unresponsive
7. Only a reboot can recover the node

With `no_path_retry 30`, the I/O is retried for ~150 seconds and then **fails with an error**. The process gets an I/O error (which it can handle) instead of hanging forever. This gives ONTAP failover enough time to complete while preventing permanent hangs.

### Applying Changes

After editing `/etc/multipath.conf`:

```bash
# Restart multipathd to apply new settings AND flush stale maps
# IMPORTANT: Use 'restart', NOT 'reload'.
# 'reload' only re-reads the config file but does NOT remove existing stale
# multipath maps. Stale maps from deleted LUNs will persist until restart.
systemctl restart multipathd

# Verify the new settings are active
multipathd show config local

# Verify no stale maps remain
multipath -ll
```

> **Why not `reload`?** `systemctl reload multipathd` only tells the daemon to re-parse `/etc/multipath.conf`. It applies new settings to *future* devices but does **not** clean up existing multipath maps. If you have stale maps from deleted LUNs (e.g., dm-X devices showing all paths in "failed faulty" state), `reload` will not remove them. Use `restart`.

### Coexistence with Existing Storage

If you have multiple storage systems using multipath (e.g., existing NetApp iSCSI + this plugin), the plugin will:

- **Not modify** your existing multipath.conf
- Share the same multipath daemon and iSCSI infrastructure
- Use device-level filtering (vendor "NETAPP") for its multipath settings

If you configure multiple plugin storage entries on the **same SVM**, use different `ontap-cluster-name` values to prevent igroup conflicts:

```bash
pvesm add netappontap storage-prod --ontap-cluster-name pve-prod ...
pvesm add netappontap storage-dev  --ontap-cluster-name pve-dev ...
```

### Mixed Environment: Manual iSCSI LVM + This Plugin

A common scenario: a PVE node already uses manually-configured iSCSI (e.g., as PVE's "iSCSI" or "LVM on iSCSI" storage type) AND has this plugin installed for additional NetApp storage. **This plugin is fully compatible with such setups, but there are critical rules to follow:**

**DO:**
- Upgrade to **v0.2.2 or later** -- automatic orphan cleanup handles this plugin's stale devices safely without affecting your manual storage.
- Let the plugin manage its own LUNs entirely.
- Only use targeted WWID flushing if manual cleanup is ever needed: `multipath -f <wwid>`.

**DO NOT:**
- **NEVER use `multipath -F` (capital F).** This flushes ALL unused multipath maps system-wide, including your manually-configured iSCSI LVM if it has no active I/O at the moment. Recovery requires `systemctl reload multipathd` or `iscsiadm -m session --rescan`.
- Do not flush WWIDs you do not recognize -- they may belong to manual storage.

**Why v0.2.2 is safe in mixed environments:**

The plugin maintains a per-storage WWID tracking file at `/var/lib/pve-storage-netapp/<storeid>-wwids.json`. It records ONLY WWIDs that came from this plugin's own `path()` calls (i.e., LUNs created by `pvesm alloc` or `qm` operations on this plugin's storage). When the orphan cleanup runs (during `status()` polling), it checks ONLY tracked WWIDs against the ONTAP LUN list. WWIDs from your manual iSCSI setup are NEVER in the tracking file, so they are NEVER touched by automatic cleanup.

**Symptoms of mixing `multipath -F` with manual LVM iSCSI:**

| Symptom | Cause | Fix |
|---------|-------|-----|
| Manual iSCSI LVM disappears from PVE after `multipath -F` on a node with no VMs using it | `multipath -F` flushed the unused map | `systemctl reload multipathd` or `iscsiadm -m session --rescan` |
| VM migration to that node fails or LVM still missing | PVE LVM plugin doesn't auto-rescan multipath | Same as above |
| This plugin's storage works fine, but manual storage is broken | `multipath -F` only affects unused maps; this plugin's active maps were preserved | Same as above |

The lesson: **after upgrading to v0.2.2, never run `multipath -F` again.** The plugin handles its own cleanup automatically and safely.

## ONTAP HA Best Practices

For production deployments, configure the ONTAP SVM to survive a controller failure without I/O interruption.

### Minimum requirement: 2 iSCSI LIFs on different controllers

A single iSCSI LIF is a single point of failure. **iSCSI/SAN LIFs do NOT auto-migrate to the partner controller** during a takeover -- only NAS LIFs do. If you have only one iSCSI LIF and the controller hosting it fails, all I/O stops until the controller is brought back. Redundancy MUST come from having multiple LIFs distributed across both controllers, with host-side multipath (MPIO) handling path selection via ALUA.

The plugin emits a syslog WARNING if the SVM has fewer than 2 iSCSI LIFs, or if all of them share one home node:

```
WARNING: Storage 'netapp1' SVM has only 1 iSCSI LIF -- no path redundancy. ...
WARNING: Storage 'netapp1' SVM has 2 iSCSI LIFs but all share home_node 'node-01'. ...
```

The check runs once every 24 hours per node. Since 0.2.32 a bad result is re-checked one
hour later and reported only if it is still bad, so a controller reboot during an ONTAP
upgrade or firmware update -- when ONTAP may list only the surviving node's LIFs -- no
longer produces this warning. A warning you do see has been observed twice, at least an
hour apart, and says so ("Seen on two checks at least 60 minutes apart").

### Recommended LIF layout

For a 2-controller HA pair:

| LIF | Home node | Home port |
|-----|-----------|-----------|
| iscsi_lif1 | node-01 | e0a |
| iscsi_lif2 | node-02 | e0a |
| iscsi_lif3 | node-01 | e0b |
| iscsi_lif4 | node-02 | e0b |

This gives 4 paths total. Lose any one component (controller, port, cable, switch) and at least 2 paths remain.

### Verify your configuration

```bash
# On ONTAP CLI
network interface show -vserver <svm> -services data_iscsi
# Expected: 2+ LIFs, distributed across home-node values

# Check LIF current location and failover targets
network interface show -vserver <svm> \
    -fields failover-policy,home-node,current-node
# All LIFs should currently be on their home-node (no recent failover)
```

### Multipath configuration on the host

On each Proxmox VE node, multipath must see all LIFs:

```bash
multipath -ll | grep -A6 NETAPP
```

You should see one entry per LUN, with paths from all LIFs:

```
3600a09807770457a795d2f314b58524a dm-9 NETAPP,LUN C-Mode
size=10G features='3 queue_if_no_path pg_init_retries 50' hwhandler='1 alua' wp=rw
`-+- policy='queue-length 0' prio=50 status=enabled
  |- 4:0:0:0 sda 8:0   active ready running
  |- 5:0:0:0 sdb 8:16  active ready running
  |- 6:0:0:0 sdc 8:32  active ready running
  `- 7:0:0:0 sdd 8:48  active ready running
```

If fewer paths than LIFs, run iSCSI discovery and login on each LIF:

```bash
for lif in 192.168.1.101 192.168.1.102 192.168.1.103 192.168.1.104; do
    iscsiadm -m discovery -t st -p $lif
    iscsiadm -m node -p $lif --login 2>/dev/null
done
```

### LUN reservation timeout

For HA failover scenarios, shorten the LUN reservation timeout from the ONTAP default (60s) to 30s:

```
# On ONTAP CLI
vserver iscsi reservation modify -vserver <svm> -timeout 30
```

After a node failure, VMs can restart on a healthy node 30 seconds sooner. Going below 20s is not recommended (transient network issues may trigger false-positive cleanup).

### What happens during ONTAP controller takeover/giveback

iSCSI/SAN LIFs do NOT migrate during takeover. Path failover is driven by the host's MPIO using ALUA path priorities. When a controller fails (or is taken over), the LIFs on that controller go offline; LIFs on the surviving controller continue serving I/O. Typical takeover and giveback completion times are **less than 10 seconds**.

The plugin's `status()` may briefly time out during the takeover window. Sequence:

> **This "briefly" assumes `ontap-portal` points at a management LIF that
> migrates** -- the cluster management LIF, or the SVM management LIF. If it
> points at the *node* management LIF of the controller that went down, the REST
> API stays unreachable until giveback, and the storage stays `inactive` for the
> whole outage even though I/O has already failed over. See the `ontap-portal`
> section under Required Options.

1. Controller A goes down. LIFs hosted on controller A become unreachable.
2. Multipath kernel module marks paths through controller A as `failed faulty`.
3. I/O continues on remaining paths through controller B (no plugin involvement).
4. ALUA group state updates: paths through controller B are now active/optimized.
5. After takeover completes (< 10s), I/O is fully served by the surviving controller.
6. On giveback, controller A returns. Same < 10s window for the path back.

After 30 seconds of failure, the plugin emits a syslog ERROR for monitoring systems:

```
Storage 'netapp1' unreachable for ~30s (failure count: 3)
```

When the storage becomes reachable again, the plugin emits a recovery message:

```
Storage 'netapp1' reachable again after N consecutive failures (~Ns outage)
```

## Acknowledgments

Special thanks to **NetApp** for generously providing the development and testing environment that made this project possible.

我們特別感謝 **NetApp 原廠**協助提供開發測試環境，使本專案得以順利完成。
