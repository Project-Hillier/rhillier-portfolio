---
title: "Homelab Infrastructure"
date: 2024-12-31
draft: false
tags: ["homelab", "infrastructure"]
---

# Homelab Infrastructure

Building production-grade infrastructure skills through hands-on homelab projects. Each version represents a phase of capability building and learning.

---

## V1.0 - Foundation (Early 2024)

**Goal:** Replace unreliable cloud services with self-hosted family infrastructure.

### The Problem
- Google Photos kept breaking sync
- Privacy concerns with cloud providers
- Wife frustrated with losing access to photos
- $200/year in subscriptions for basic services

### The Solution
Built minimal but functional homelab to host critical family services locally.

### Infrastructure
- **Hardware:** Dell server (inherited from work decommission)
- **Hypervisor:** Proxmox VE (first time using)
- **Storage:** QNAP NAS (already owned)
- **Network:** Basic home router

### Services Deployed
**Immich** - Self-hosted photo management
- Migrated 5,000+ family photos from Google Photos
- Mobile app auto-backup working reliably
- Wife can access photos anywhere via app
- **Result:** No more sync failures, privacy restored

**Jellyfin** - Media server
- Family movie collection accessible on all devices
- Better than paying for multiple streaming services

### Key Learnings
- Proxmox basics (VMs, storage, networking)
- Docker fundamentals
- NFS for shared storage
- The importance of backups (learned the hard way)
- Family buy-in is critical (wife needed reliable access)

### Challenges
- Initially stored photos on VM local disk (bad idea)
- No monitoring = didn't know when things broke
- Manual deployments = slow and error-prone
- Single point of failure (one server)

### Time Investment
- Initial setup: 2 weekends
- Learning curve: Steep but rewarding
- Maintenance: ~2 hours/month

**Status:** Production-stable, family dependent on it

---

## V1.5 - Operational Excellence (Dec 2024)

**Goal:** Make V1.0 reliable, monitored, and maintainable.

### What Changed
Transformed from "working" to "production-ready" infrastructure.

### Infrastructure Improvements

**Compute:**
- Optimized Proxmox host (freed 18GB RAM by tuning ZFS ARC)
- Expanded VM storage from 130GB to 610GB (added NVMe)
- Standardized 3 VMs with clear responsibilities
- Enabled VM autostart (survive reboots)

**Storage Architecture:**
```
Proxmox Host:
├─ 610GB NVMe+SSD → VM disks (local, fast)
├─ 298GB ZFS Mirror → VM backups (reliable)
└─ NFS to QNAP → Application data (shared)

QNAP NAS:
├─ 7.3GB → Immich photos
├─ 73GB → Jellyfin media  
└─ 842GB free → Room to grow
```

**Backup Strategy:**
- Automated daily VM backups to ZFS (7-day retention)
- Weekly sync to QNAP offsite location (30-day retention)
- Tested restore procedures (they work!)

### Services Added

**Vaultwarden** - Password management
- No more shared Excel file with passwords
- 2FA enabled
- Family password vault

**Nginx Proxy Manager** - Reverse proxy
- Clean URLs for all services
- SSL certificates managed automatically

**Monitoring Stack** - Prometheus + Grafana
- Actually know when things break
- Resource usage tracking
- Planning capacity upgrades

**Cloudflare Tunnels** - External access
- Solved double-NAT problem
- No port forwarding needed
- Services accessible from anywhere:
  - photos.rhillier.dev
  - jellyfin.rhillier.dev
  - vault.rhillier.dev

### Technical Deep Dives

**Immich Database Issues (Dec 29-30)**
- Duplicate key constraints causing upload failures
- Learned: Database indexes vs constraints
- Solution: Dropped overly strict unique indexes
- Result: Uploads work, duplicates handled in UI

**Memory Optimization**
- Problem: 40GB/44GB RAM used, VMs only using 3.5GB
- Cause: ZFS ARC cache consuming 20GB for backup storage
- Solution: Limited ARC to 2GB (backups don't benefit from cache)
- Result: Freed 18GB for future services

**Storage Migration**
- Moved Immich photos from VM disk to QNAP NFS
- Freed 8GB on VM
- Better for backups (NAS already in RAID1)
- Learned: NFS mount options matter (_netdev, noatime)

### Current VM Layout

**VM 201 - docker-apps (10.0.1.15)**
- 4 CPU cores, 8GB RAM, 100GB disk
- Immich photo server
- Dockge container management
- Primary application host

**VM 202 - jellyfin (10.0.1.12)**
- 4 CPU cores, 8GB RAM, 50GB disk
- Jellyfin media server
- NFS mount to media library

**VM 203 - nginx-proxy (10.0.1.13)**
- 2 CPU cores, 2GB RAM, 30GB disk
- Nginx Proxy Manager
- Vaultwarden
- Prometheus + Grafana
- Cloudflare tunnel

### Automation Achieved
- VM backups run automatically (2AM daily)
- QNAP sync runs weekly (Sunday 4AM)
- Monitoring alerts on failures
- Services restart on VM reboot

### Metrics

| Metric | Value |
|--------|-------|
| **Uptime** | 99.5% (one planned outage) |
| **Photos Stored** | 5,000+ |
| **Storage Used** | ~90GB total |
| **Power Draw** | 60-80W average |
| **External URLs** | 3 services via Cloudflare |
| **Backup Success Rate** | 100% (last 30 days) |

### Key Learnings
- Monitoring is not optional (saved hours of troubleshooting)
- Memory is cheap, optimize storage first
- NFS works great for application data
- Database constraints need careful consideration
- Cloudflare tunnels solve many problems
- Documentation during troubleshooting pays off

### What's Left for V1.5
- [ ] Deploy Uptime Kuma (service monitoring)
- [ ] Configure Homepage dashboard
- [ ] Finish Grafana dashboards
- [ ] Automate Vaultwarden backups
- [ ] Emergency access documentation

**Status:** 90% complete, production-stable

---

## Future Versions

### V2.0 - Storage & IaC (Q1 2025)

**Goals:**
- Proper storage infrastructure (TrueNAS)
- Infrastructure as Code implementation
- Additional compute capacity

**Planned:**
- Build TrueNAS server to replace QNAP bridge solution
- Terraform for VM provisioning automation
- Ansible for service deployment automation
- Deploy Dell R430 with Rocky Linux 9
- VLAN network segmentation planning

### V3.0 - Advanced Networking (Q2 2025)

**Goals:**
- Complete network segmentation
- Multi-site connectivity
- Enhanced security

**Planned:**
- VLAN implementation (Management, Services, IoT, Guest)
- Site-to-site VPN (WireGuard or OpenWRT router)
- SSO with Authentik
- Certificate management automation
- Advanced monitoring and alerting

### V4.0 - Academic HPC Cluster (2026)

**Goals:**
- Provide free computational resources to PhD students
- Learn HPC architecture and workload management
- Demonstrate enterprise-scale infrastructure skills

**Infrastructure:**
- 4x Dell PowerEdge R640 servers (448 CPU cores total)
- 40Gb InfiniBand interconnect (Mellanox IS5022)
- Hybrid orchestration: Kubernetes (web services) + Slurm (batch jobs)
- Mac Mini control plane (always-on, power management)
- Intelligent power scheduling (85% cost reduction)

**Target:** Illinois Institute of Technology research labs

**Timeline:** 2-year project with clear exit strategy

---

## Skills Demonstrated

**Current (V1.0-1.5):**
- ✅ Virtualization (Proxmox)
- ✅ Container orchestration (Docker)
- ✅ Storage management (ZFS, NFS)
- ✅ Networking (VLANs, reverse proxy, tunnels)
- ✅ Monitoring and observability
- ✅ Backup and disaster recovery
- ✅ Troubleshooting and debugging

**In Progress (V2.0):**
- 🔄 Infrastructure as Code (Terraform, Ansible)
- 🔄 Configuration management
- 🔄 Advanced storage (TrueNAS, Ceph)

**Planned (V3.0-4.0):**
- 📋 Kubernetes orchestration
- 📋 HPC workload management (Slurm)
- 📋 High-speed networking (40Gb InfiniBand)
- 📋 Multi-site architecture
- 📋 Security hardening (SSO, zero-trust)

---

## Why This Matters

**For Career Transition:**
- Hands-on experience with production-grade tools
- Demonstrable problem-solving skills
- Portfolio of real infrastructure work
- Understanding of operational challenges
- Not just theory - production systems supporting real users

**For Learning:**
- Break things safely in controlled environment
- Iterate quickly without corporate constraints
- Learn from mistakes without major consequences
- Build muscle memory with enterprise tools

**For Family:**
- Reliable services they actually use daily
- Privacy-focused alternatives to big tech
- Cost savings ($200+/year in subscriptions eliminated)
- Teaching moment for kids (dad's "computer room")

---

## Blog Posts

- [Homelab V1.0: Building a Family Archive](/posts/homelab-v1/)
- [V1.5: Debugging Immich and Optimizing Infrastructure](/posts/homelab-v1-5/) (coming soon)

---

*Last updated: December 31, 2024*
