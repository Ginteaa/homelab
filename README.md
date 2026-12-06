<div align="center">

# 🏠 Homelab

**Self-hosted home server on Proxmox VE — private services, zero public exposure.**

![Proxmox](https://img.shields.io/badge/Proxmox_VE_9-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian_12_|_13-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)

</div>

---

A home server built on **Proxmox VE**, running private services in lightweight **LXC containers** and reachable remotely only through a **Tailscale** private network.

I built it to learn virtualization, Linux administration and networking hands-on, and to replace cloud services (photos, passwords, documents, file sharing, to-do lists) with infrastructure I control.

> [!IMPORTANT]
> **Nothing is exposed to the public internet.** Every service is reachable only from authorized devices on my tailnet.

## 📑 Contents

- [Architecture](#-architecture)
- [Hardware](#-hardware)
- [Services](#-services)
- [Networking & remote access](#-networking--remote-access)
- [Operations](#%EF%B8%8F-operations)
- [Lessons learned](#-lessons-learned)
- [Roadmap](#%EF%B8%8F-roadmap)

---

## 🗺 Architecture

```mermaid
flowchart LR
    subgraph Remote["🌍 Remote devices"]
        D["💻 📱 Tailscale client"]
    end

    subgraph LAN["🏠 Home LAN · 192.168.1.0/24"]
        R["📡 ISP router<br/>.254"]
        subgraph PVE["🖥 Proxmox VE 9 · pve · .200"]
            TS["🔀 Tailscale<br/>subnet router"]
            CT100["📸 CT 100 · Immich<br/>.201"]
            CT101["🔔 CT 101 · WUD<br/>.205"]
            CT105["✅ CT 105 · Vikunja<br/>.206"]
            CT102["🔐 CT 102 · Vaultwarden<br/>.202"]
            CT103["📄 CT 103 · paperless-ngx<br/>.203"]
            CT104["📤 CT 104 · Gokapi<br/>.204"]
        end
    end

    D == "WireGuard tunnel" ==> TS
    TS --> CT100
    TS --> CT101
    TS --> CT105
    CT101 -. "Docker API via socket proxy" .-> CT100
    R --- PVE
    D -. "HTTPS · tailscale serve" .-> CT102
    D -. "HTTPS · tailscale serve" .-> CT103
    D -. "HTTPS · tailscale serve" .-> CT104

    classDef host fill:#E57000,stroke:#B35800,color:#fff
    classDef svc fill:#1f2937,stroke:#4b5563,color:#fff
    classDef ts fill:#242424,stroke:#888,color:#fff
    class TS ts
    class CT100,CT101,CT102,CT103,CT104,CT105 svc
```

> [!TIP]
> **Two ways in.** Immich, WUD and Vikunja are reached through the host acting as a **subnet router**. Vaultwarden, paperless-ngx and Gokapi are **tailnet nodes themselves**, so they get their own name and a valid HTTPS certificate.

## 🔧 Hardware

| | |
|---|---|
| **Hypervisor** | Proxmox VE 9.2, single node (`pve`) |
| **CPU / RAM** | 4 cores · 12 GB |
| **Storage** | Samsung 850 EVO 500 GB SSD — host root + LVM-thin pool (`local-lvm`) for all containers |
| | SK hynix 256 GB NVMe — not used by Proxmox yet |
| **Network** | Linux bridge `vmbr0`, static addressing |

## 📦 Services

| | Service | Purpose | Access |
|:-:|---|---|---|
| 📸 | **Immich** · `CT 100` | Phone photo backup and gallery | Subnet router |
| 🔔 | **WUD** · `CT 101` | [What's Up Docker](https://getwud.github.io/wud/) — tracks new image versions across the server | Subnet router |
| 🔐 | **Vaultwarden** · `CT 102` | Bitwarden-compatible password manager | 🔒 HTTPS via `tailscale serve` |
| 📄 | **paperless-ngx** · `CT 103` | Document archive for university material, by subject | 🔒 HTTPS via `tailscale serve` |
| 📤 | **Gokapi** · `CT 104` | Self-hosted file sharing with expiring links | 🔒 HTTPS via `tailscale serve` |
| ✅ | **Vikunja** · `CT 105` | To-do lists and project tracking | Subnet router |

<details>
<summary><b>Deployment details</b></summary>

<br>

Every service lives in **its own Debian LXC container with Docker Compose inside**, so each one can be backed up, restarted or rebuilt on its own.

| CT | Service | OS | Cores / RAM | Disk | Notes |
|---|---|---|---|---|---|
| 100 | Immich | Debian 12 | 2 / 4 GB | 120 GB | `/opt/immich`: server, machine learning, Postgres (VectorChord), Valkey. Image pinned to `v3` |
| 101 | WUD | Debian 12 | 2 / 1 GB | 20 GB | Watches its own Docker and Immich's (see below) |
| 102 | Vaultwarden | Debian 12 | 1 / 1 GB | 8 GB | `/opt/vaultwarden` |
| 103 | paperless-ngx | Debian 12 | 3 / 4 GB | 18 GB + 30 GB | Postgres 18 + Valkey; dedicated data disk at `/mnt/paperless` |
| 104 | Gokapi | Debian 13 | 2 / 1 GB | 20 GB | |
| 105 | Vikunja | Debian 12 | 3 / 2 GB | 20 GB | `/opt/vikunja`. Image pinned to `2.8.0` |

All containers use **static IPs** and **start at boot**.

</details>

## 🌐 Networking & remote access

- **Subnet router** — Tailscale on the Proxmox host advertises `192.168.1.0/24` to the tailnet, so services without Tailscale installed (Immich, WUD, Vikunja) are still reachable remotely.
- **Real HTTPS** — Vaultwarden, paperless-ngx and Gokapi run Tailscale inside their containers and get valid certificates through `tailscale serve` (tailnet only). Vaultwarden *requires* this: browsers only allow its web vault's cryptography over HTTPS.
- **Funnel disabled** — nothing is reachable from outside the tailnet.
- **DNS** — moving toward Tailscale **MagicDNS**.

## ⚙️ Operations

| | |
|---|---|
| 🌙 **Scheduled power cycling** | A systemd timer powers the host off at 01:00; the BIOS RTC alarm turns it back on at 08:00, and containers return automatically on boot |
| 🔔 **Update tracking** | WUD checks every hour for newer images, both on its own host and on Immich's Docker through a [docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy), so the Docker socket itself is never exposed. Updates stay manual: WUD only notifies |
| 📌 **Version pinning** | Services with breaking upgrades (Immich, Vikunja) are pinned to a version and updated deliberately, after reading the release notes |

## 💡 Lessons learned

- **Subnet routes can hijack your own LAN.** With `--accept-routes` on, my PC at home learned `192.168.1.0/24` through the tunnel from `pve`: traffic to the router went through Tailscale, the wired default route was lost and everything fell back to slow Wi-Fi. Clients that live on the same LAN as the subnet router should keep `--accept-routes=false`, and `ip route show table 52` is the first place to look.
- **Some apps need real HTTPS, not just a private network.** Vaultwarden's web vault refuses to work over plain HTTP, which is what led to running Tailscale inside the container and using `tailscale serve`.
- **Check the router before planning a DNS server.** I set up Pi-hole, then found out the ISP router doesn't allow custom DNS servers, so it could never become the network-wide resolver. I removed it and reused the container slot.
- **One service, one container.** Keeping each service in its own LXC makes resource limits, backups and rebuilds independent of each other.

## 🛣️ Roadmap

- [ ] 📊 **Monitoring** — Prometheus + Grafana in a dedicated container, with `prometheus-pve-exporter` and `node_exporter` on the host
- [ ] 💾 **3-2-1 backups** — scheduled `vzdump` of the containers, Borg from my PCs to the server, plus a nightly encrypted `rclone sync` off-site
- [ ] 🗄 **Use the NVMe** — put the second SSD to work (backups or a separate storage pool)
- [ ] ☁️ **Nextcloud** — shared file space with friends for university material
- [ ] 🔁 **NetBird (self-hosted)** — evaluating it as a Tailscale replacement
- [ ] 🖥 **Second node** — HP ProDesk 600 G3 DM (i5-7500T, 12 GB RAM), plus a mini PC for **OpenWRT** experiments
- [ ] ☸️ **Clustering** — Proxmox cluster, then **Kubernetes** on top (needs a third node or a QDevice for quorum)
