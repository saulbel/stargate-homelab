# Proxmox

Proxmox is a **Type 1 hypervisor** based on KVM—essentially _Debian + KVM + GUI_.  
It's my homelab choice because it's pure Linux under the hood and doesn't require special hardware like ESXi.

---

## Hardware Overview

This is the hardware used for hosting Proxmox:

![proxmox-hw](../pictures/hardware.png)

**Storage distribution:**
- **NVME 2242 256GB:** `Proxmox OS`, `VM ISOs`, and `Container templates`
- **NVME 2280 1TB:** `VMs and CTs storage`
- **HDD 2.5 2TB:** `Media`

---

## Self-Hosted Services

Currently hosted on my NUC:

![proxmox](../pictures/proxmox.png)

### VMs (K3s cluster)
Rancher creates the K3s nodes. See [Kubernetes](/kubernetes/README.md#self-hosted-apps) for the apps in the cluster.

### LXCs
- [Adguard](/docker/adguard): Adblock + DNS server
- [Amule](/docker/amule): P2P downloads
- Bots: Telegram bots (LXC 129)
- [Bookstack](/docker/bookstack): Wiki
- [Caddy](/docker/caddy): Reverse proxy
- [Deluge](/docker/deluge): Torrent downloads
- [Handbrake](/docker/handbrake): Transcoder
- [Homepage](/docker/homepage): Dashboard
- [Infisical](/docker/infisical): Secrets management
- [Jackett](/docker/jackett): Trackers
- [Kavita](/docker/kavita): Library
- [Minio](/docker/minio): S3 storage
- [NFS](/automation/terraform/lxc.tf): NFS server for the K3s CSI driver (LXC 126)
- PBS: Proxmox Backup Server (LXC 109)
- [Playground](/docker/playground): Test LXC (LXC 121)
- [Plex](/docker/plex): Media player
- [Radarr](/docker/radarr): Movie manager
- [Rancher](/docker/rancher): Kubernetes management
- [Sonarr](/docker/sonarr): TV show manager
- [Tautulli](/docker/tautulli): Plex stats
- [Vaultwarden](/docker/vaultwarden): Password vault

---

## Proxmox Addons

While I don't recommend heavy customization of the Proxmox host, I do use a couple of helpful addons:
- **Tailscale:** Remote access from anywhere
- **PVE exporter:** Scrape metrics and store them securely (I use Tailscale in order to expose those metrics safely)

---

## PBS Datastore

The PBS datastore is an NFS export on `ubuntu-arm` (OCI), reached through Tailscale and bind-mounted in the LXC 109. If the LXC starts before the mount, PBS sees an empty folder and the backups fail. After a power cut the router can also take longer than Proxmox to come up.

For this reason fstab does not mount it at boot (`noauto`) and the LXC has `start_on_boot = false`. A systemd unit mounts the export, retries every 30 seconds until it works, and then starts the LXC.

`/etc/fstab`:

```
100.71.1.46:/mnt/nfs /mnt/nfs-oci/ nfs nfsvers=3,defaults,_netdev,noauto 0 0
```

`/etc/systemd/system/pbs-datastore.service`:

```ini
[Unit]
Description=Mount the OCI NFS export and start the PBS container
Wants=network-online.target tailscaled.service
After=network-online.target tailscaled.service pve-guests.service
StartLimitIntervalSec=0

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/sh -c 'mountpoint -q /mnt/nfs-oci || mount /mnt/nfs-oci'
ExecStart=/bin/sh -c 'pct status 109 | grep -q running || pct start 109'
Restart=on-failure
RestartSec=30
TimeoutStartSec=180

[Install]
WantedBy=multi-user.target
```

```sh
systemctl daemon-reload
systemctl enable --now pbs-datastore.service
```

---

## Proxmox Metrics

I use [PVE exporter](/observability/prometheus/README.md) to expose all metrics from Proxmox VMs and LXCs.

---

## Proxmox Template Creation

Rancher creates every cluster node by cloning a `cloud-init` template. The template must have the QEMU guest agent and use `x86-64-v2-AES` as CPU type (required by the node driver).

**Steps to create the template (VMID `200`):**
```sh
wget https://cloud.debian.org/images/cloud/trixie/latest/debian-13-genericcloud-amd64.qcow2
virt-customize -a debian-13-genericcloud-amd64.qcow2 --install qemu-guest-agent --run-command 'systemctl enable qemu-guest-agent' --truncate /etc/machine-id
qemu-img resize debian-13-genericcloud-amd64.qcow2 20G
qm create 200 --name debian-13 --memory 2048 --cores 2 --cpu x86-64-v2-AES --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single --agent 1 --serial0 socket --vga serial0 --ostype l26
qm importdisk 200 debian-13-genericcloud-amd64.qcow2 local-lvm
qm set 200 --scsi0 local-lvm:vm-200-disk-0,discard=on,ssd=1 --boot order=scsi0
qm set 200 --ide2 local-lvm:cloudinit
qm template 200
```

**Pool and permissions for Rancher:** the template and every node live in the `rancher-managed` pool. The `rancher@pve` user (and its API token) only has the `RancherPVENode` role on that pool, plus `Sys.Audit`, `Datastore.Audit`, `Datastore.AllocateSpace` and `SDN.Use` on `/`, so a leaked token cannot touch the rest of the VMs and LXCs.
```sh
pveum pool add rancher-managed
pveum pool modify rancher-managed --vms 200
```

**Extra packages without rebuilding the template:** nodes get `nfs-common` (needed by the NFS CSI driver) from a cloud-init vendor snippet, referenced as `cicustom: vendor=local:snippets/rancher.yaml` in the `PveConfig`:
```yaml
#cloud-config
package_update: true
packages:
  - nfs-common
```
