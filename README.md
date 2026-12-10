# Aegis-Seg: Zero-Trust Segmented Infrastructure, Attack/Defense Range & Least-Privilege Architecture

![Aegis-Seg Full Architecture](assets/architecture/aegis-seg-architecture.png)

A defense-in-depth infrastructure and security validation range engineered around strict network segmentation, OS role separation, centralized telemetry, blast-radius containment, and zero-trust least-privilege access control.

---

## Table of Contents
1. [Architectural Readout & Security Rationale](#architectural-readout--security-rationale)
2. [Architecture & OS Role Separation](#architecture--os-role-separation)
3. [Defense-in-Depth Security Controls](#defense-in-depth-security-controls)
4. [Live Containment & Access Proof](#live-containment--access-proof)
5. [Pentest Reports & Offensive Engagements](#pentest-reports--offensive-engagements)
6. [Blue Team Investigations & DFIR Case Logs](#blue-team-investigations--dfir-case-logs)
7. [Implementation Roadmap & Future Enhancements](#implementation-roadmap--future-enhancements)
8. [Lessons Learned](#lessons-learned)
9. [Repository Layout](#repository-layout)
10. [Tech Stack & Tooling](#tech-stack--tooling)
11. [Planned Upgrades & Expansion Roadmap](#planned-upgrades--expansion-roadmap)
12. [Author](#author)

---

## Architectural Readout & Security Rationale

Every tier in `assets/architecture/aegis-seg-architecture.png` enforces a strict trust boundary so compromise or misconfiguration in one plane cannot pivot into adjacent systems:

### Tier 1 — Operator Workstations & Out-of-Band SecOps
- **Ubuntu WSL2 (`Main` Management Plane):** Sole administrative control host using `ed25519` key-only SSH, local port-forwarding tunnels, and the `cyberlab-ctl` lifecycle CLI. Keeping offensive tools off this plane prevents compromised scripts from harvesting admin SSH keys or credentials.
- **Kali Linux WSL2 (Red-Team / Attacker Node):** Dedicated exclusively to offensive validation against authorized CyberLab targets, isolated from management SSH agent sockets and production controls.
- **Travel Router Stateful Firewall:** Sits upstream of the SecOps station and enforces a stateful ingress policy—permitting inbound log/telemetry streams **only** from WSL2 Ubuntu and hardened VPS peers while dropping all other unsolicited inbound traffic.
- **Parrot OS SecOps Laptop (Out-of-Band Monitoring & DFIR):** Operates independently behind the travel router to run `tcpdump`/`tshark` packet captures, verify WireGuard mesh state, and ingest logs out-of-band.

### Tier 2 — Encrypted WireGuard Overlay Mesh (`Tailscale CGNAT 100.64.0.0/10`)
- **Identity-Bound Overlay Transport:** Eliminates public exposure of SSH (`22`), Pelican Panel (`8080`), Wings API (`8443`), and CyberLab endpoints (`3000`, `4566`, `8081–8083`).
- **Peer Role Segregation:**
  - **Admin Peer (`100.64.10.10`):** Full administrative SSH, panel management, and CyberLab range access.
  - **Parrot SecOps Peer (`100.64.10.20`):** Out-of-band telemetry, packet audit, and CyberLab inspection paths.
  - **Delegated Subusers (`Rivers & Shep` — `100.64.20.30`):** Permitted strictly to the Pelican web panel and assigned game console with mandatory TOTP 2FA; blocked at the packet filter from CyberLab ports and host SSH.

### Tier 3A & 3B — Public Perimeter (`192.0.2.1`) & Hardened Remote VPS (`100.64.10.1`)
- **Untrusted Public Internet (3A):** Public players connect **only** on dedicated UDP gameplay ports; all external probes to SSH, Panel, Wings, or CyberLab are dropped at `UFW`.
- **Host `UFW` + `iptables DOCKER-USER` (`tailscale0`):** Inspects `tailscale0` source IPs before packets reach Docker bridges—permitting Admin and Parrot peers into CyberLab ports while dropping subusers and blocking lateral bridge pivoting (`virbr-lab` -> Production `DROP`).
- **Production Hosting Plane (Docker):** Runs `/srv/pelican` (`:8080`) and Wings (`:8443`) bound to Tailscale with single-server RBAC, strong passwords, mandatory 2FA, and an automated `systemd` watchdog.
- **Isolated CyberLab Bridge (`172.28.0.0/24`):** Hosts ephemeral targets (`LocalStack AWS :4566`, `OWASP Juice Shop :3000`, `DVWA :8081`, `CyberChef :8082`, `Httpbin SSRF :8083`) spun up on demand via `cyberlab-ctl`.

---

## Architecture & OS Role Separation

| Host / Zone | Role & Primary Responsibility | Network & Egress Policy |
| :--- | :--- | :--- |
| **Ubuntu WSL2 (`Main`)** *(Management Plane)* | Master management host, container orchestration, `cyberlab-ctl` lifecycle control, and baseline connectivity. No offensive tooling installed. | Restricted management access; hardened `ed25519` SSH and Tailscale tunnels only. |
| **Kali Linux WSL2** *(Dedicated Attack Host)* | Dedicated offensive security, vulnerability validation, and red-team attack simulation node. | Scoped strictly to authorized CyberLab ports over Tailscale; isolated from production game and management planes. |
| **Parrot OS + Travel Router** *(SecOps & DFIR Hub)* | Out-of-band observability, packet capture (`tcpdump`/`tshark`), centralized log aggregation, and DFIR timeline verification. | Travel router permits explicit log ingress **only** from WSL2 Ubuntu and VPS peers; all other unsolicited inbound dropped. |
| **Isolated CyberLab Bridge** *(172.28.0.0/24)* | Hosts `LocalStack AWS`, `OWASP Juice Shop`, `DVWA`, `CyberChef`, and `Httpbin SSRF` for repeatable attack/defense labs. | Tailscale-bound and gated by `iptables DOCKER-USER` peer allowlists; ephemeral lifecycle via `cyberlab-ctl`. |
| **Production Hosting Plane** *(Pelican + Game Servers)* | Dedicated multiplayer game server hosting managed via **Pelican Panel** and **Wings**. | Accessible strictly over **Tailscale** mesh VPN with strong password policy, mandatory TOTP **2FA**, and single-server least-privilege RBAC. |

---

## Defense-in-Depth Security Controls

- **Docker-Aware Packet Enforcement (`DOCKER-USER`):** Enforces source-IP filtering directly in `iptables DOCKER-USER` on `tailscale0` so container port mappings cannot bypass host firewall policies.
- **Out-of-Band Telemetry & Forensics on Parrot OS:** Host authentication logs, firewall drop events, and mesh telemetry stream behind a stateful travel router to **Parrot OS**, enabling independent verification during **Kali Linux** simulations.
- **Workload Micro-Segmentation:** Ephemeral CyberLab targets (`172.28.0.0/24`) run on an isolated Docker bridge separated from the production Pelican/Wings plane with inter-bridge forwarding blocked.
- **Zero-Trust Delegated Administration:** Delegated game server operators (**Rivers** and **Shep**) authenticate through **Tailscale** before reaching **Pelican**, where permissions are scoped *exclusively* to their assigned server controls alongside mandatory **2FA**.

---

## Live Containment & Access Proof

All verification screenshots are sanitized (real Tailscale CGNAT IPs, hostnames, and credentials redacted) and organized under `assets/screenshots/`:

| Security Control | Verification Artifact | Enforcement Summary |
| :--- | :--- | :--- |
| **Host `UFW` & `iptables DOCKER-USER` Segmentation** | ![Firewall Segmentation Proof](assets/screenshots/01-firewall-segmentation.png) | Default-deny external perimeter plus `DOCKER-USER` peer rules restricting CyberLab ports (`3000`, `4566`, `8081–8083`) exclusively to Admin and Parrot SecOps peers. |
| **Ephemeral CyberLab Range Lifecycle (`cyberlab-ctl`)** | ![CyberLab Status Proof](assets/screenshots/02-cyberlab-status.png) | Isolated `172.28.0.0/24` containers (`LocalStack AWS`, `Juice Shop`, `DVWA`, `CyberChef`, `Httpbin`) verified healthy with Tailscale-bound listeners. |
| **Least-Privilege Delegated RBAC & 2FA (Rivers)** | ![Rivers RBAC Proof](assets/screenshots/03a-rivers-rbac-2fa.png) | Scoped subuser operator permissions enforcing single-server isolation, mandatory 2FA, and zero SFTP/host escalation paths. |
| **Least-Privilege Delegated RBAC & 2FA (Shep)** | ![Shep RBAC Proof](assets/screenshots/03b-shep-rbac-2fa.png) | Granular server console permissions with mandatory 2FA and strict boundary separation from adjacent infrastructure planes. |
| **Out-of-Band Parrot OS Mesh & Socket Audit** | ![Parrot Mesh Audit Proof](assets/screenshots/04-parrot-mesh-audit.png) | Independent WireGuard/Tailscale peer posture and listening socket audit captured from the Parrot OS SecOps node behind the travel router. |

---

## Pentest Reports & Offensive Engagements

| Report ID | Date | Target Scope | Attack Vector / Focus | Status | Report Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | | | | | |

---

## Blue Team Investigations & DFIR Case Logs

| Case ID | Date | Trigger / Alert Source | Investigation Summary & Forensic Artifacts | Outcome | Case File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | | | | | |

---

## Implementation Roadmap & Future Enhancements

### Phase 1: Repository Initialization & Visual Proof Capture
- [x] Finalize vector architecture diagram (`assets/architecture/aegis-seg-architecture.png`)
- [x] Capture and redact terminal screenshots across **Ubuntu**, **VPS Firewall**, **CyberLab**, and **Parrot OS**
- [x] Capture and redact **Pelican** least-privilege role and **Tailscale** 2FA enforcement screenshots (`Rivers` & `Shep`)
- [x] Verify zero leaked IPs, hostnames, or tokens prior to public push

### Phase 2: Documentation & Sanitized Configs
- [ ] Publish sanitized firewall rules (`configs-sanitized/firewall/`) proving `DOCKER-USER` & `UFW` containment
- [ ] Publish sanitized log-forwarding configs (`configs-sanitized/logging/`) showing telemetry flow to **Parrot OS**
- [ ] Publish sanitized Tailscale ACL & Pelican RBAC JSON (`configs-sanitized/access-control/`)

### Phase 3: Hardware Perimeter Upgrade & Continuous Red-Teaming
- [ ] **OPNsense Hardware Firewall & 802.1Q VLAN Segmentation:** Deploy OPNsense upstream of the local operator and lab environment to enforce stateful inter-VLAN default-deny policies (`MGMT`, `OFFENSE`, `SECOPS`, `PROD`) and an explicit outbound WAN kill-switch for offensive testing interfaces.
- [ ] **Ongoing Adversarial Validation via [`LuiyTheNinja/Aegis-Strike`](https://github.com/LuiyTheNinja/Aegis-Strike):** Integrate automated attack-path validation and red-team exercises against the isolated CyberLab range using **Aegis-Strike** *(repository kept private during initial attack-path execution; sanitized pentest reports, PCAPs, and remediation findings will be published directly into `reports/pentests/` and `reports/blue-team/` upon completing the first engagement)*.

---

## Lessons Learned

- **Filter Docker Traffic in `DOCKER-USER`, Not Just `UFW`:** Standard `UFW` `INPUT` rules do not stop forwarded packets destined for published Docker ports; anchoring peer allowlists in `iptables DOCKER-USER` closes that gap cleanly.
- **Centralize Logs Behind a Stateful Boundary Before Testing:** Shipping logs into **Parrot OS** behind a travel router with explicit source allowlists turns every offensive test into an immediate blue-team detection exercise.
- **Separate Management, Offense, SecOps, and Production:** Keeping **Ubuntu WSL2** (management), **Kali WSL2** (attacks), **Parrot OS** (monitoring/DFIR), and production game servers decoupled eliminates accidental cross-talk.
- **Pair Network Identity with RBAC & 2FA:** Requiring **Tailscale** before **Pelican** even loads—combined with single-server RBAC, strong passwords, and **2FA**—closes off lateral movement for delegated operators.

---

## Repository Layout

    aegis-seg/
    ├── README.md
    ├── LICENSE
    ├── .gitignore
    ├── docs/
    ├── reports/
    │   ├── pentests/
    │   └── blue-team/
    ├── configs-sanitized/
    ├── scripts/
    └── assets/
        ├── architecture/
        │   └── aegis-seg-architecture.png
        ├── screenshots/
        │   ├── 01-firewall-segmentation.png
        │   ├── 02-cyberlab-status.png
        │   ├── 03a-rivers-rbac-2fa.png
        │   ├── 03b-shep-rbac-2fa.png
        │   └── 04-parrot-mesh-audit.png
        └── photos/

---

## Tech Stack & Tooling

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-222222?style=for-the-badge&logo=tailscale&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=for-the-badge&logo=opnsense&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Parrot OS](https://img.shields.io/badge/Parrot_OS-15C2E5?style=for-the-badge&logo=parrotsecurity&logoColor=black)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## Planned Upgrades & Expansion Roadmap

This section outlines the planned next stages for **Aegis-Seg**: integrating an **OPNsense** hardware firewall with **802.1Q VLAN** segmentation, expanding **Pelican / Wings** game server capacity, deploying an isolated **honeypot** feeding **Parrot OS** telemetry, capturing sanitized **planned-state** screenshots, and running continuous adversarial validation via **`Aegis-Strike`**. **WIP - Currently Private**

### 1. OPNsense Hardware Perimeter & 802.1Q VLAN Segmentation

Place a dedicated **OPNsense** hardware firewall upstream of operator workstations, the travel router, and local switching/hypervisor infrastructure (`Cisco Catalyst 3750` / `2950` switches, `Dell PowerEdge R620` / `Proxmox VE`) to enforce stateful zone isolation:

- **Planned 802.1Q VLAN Zones:**
  - `VLAN 10` (`MGMT`) — Administrative control hosts (`Ubuntu WSL2` management plane) and out-of-band management interfaces.
  - `VLAN 20` (`OFFENSE`) — Dedicated offensive testing interfaces (`Kali Linux` / attack range) behind a **default-deny WAN kill-switch** so simulated payloads or misconfigured tools cannot reach the external internet.
  - `VLAN 30` (`SECOPS`) — `Parrot OS` telemetry, packet capture, and SIEM/DFIR collection behind stateful ingress rules.
  - `VLAN 40` (`PROD_LAB`) — Local hypervisor/lab workloads (`Proxmox VE` / `Dell PowerEdge R620`) isolated from offensive traffic unless explicitly permitted.
- **Firewall & Routing Policy:**
  - Default-deny inter-VLAN routing with explicit allow rules only where needed (such as log forwarding to `VLAN 30` or authorized targets in `VLAN 20`).
  - Keep management (`SSH`, `Pelican`, `Wings`) off public WAN interfaces—maintain control-plane access over the **Tailscale** overlay mesh.

### 2. Scaling Game Servers on Pelican & Wings

Scale **Pelican Panel** and **Wings** game server hosting (such as additional `Arma Reforger`, `Arma 3`, or co-op instances) without weakening subuser isolation or exposing host/lab planes:

- **Per-Server Containment & RBAC:**
  - Isolate each game server under **Wings** with defined CPU, memory, and disk limits plus `systemd` health/watchdog monitoring.
  - Enforce single-server least-privilege RBAC for delegated operators (**Rivers**, **Shep**, and any added maintainers), paired with strong passwords and mandatory **TOTP 2FA**.
- **Segment Separation:**
  - Keep Pelican Panel and Wings management endpoints bound to **Tailscale** peers while exposing only required game ports on the public edge.
  - Keep the `CyberLab` bridge (`172.28.0.0/24`) and `iptables DOCKER-USER` peer allowlists separate from production game server bridges.

### 3. Honeypot Deployment & Parrot OS Telemetry Correlation

Add a dedicated honeypot sensor (aligned with the `sentinel-node` pattern—such as **Cowrie** for SSH/Telnet lures with **Prometheus / Grafana / Loki / Promtail** observability) to observe attacker behavior without risking production or lab workloads:

- **Isolation & Log Shipping:**
  - Run the honeypot inside its own isolated container and network namespace—sharing zero credentials, SSH keys, or internal Docker bridges with Pelican/Wings or `CyberLab`.
  - Stream honeypot authentication/command logs, firewall drop counters, and container events to **Parrot OS** (and/or SIEM storage) for timeline reconstruction and IOC tracking.
- **Red/Blue Validation Loop (`Aegis-Strike` + `Aegis-Seg`):**
  - Execute attack-path validation from **Kali Linux** / **`Aegis-Strike`** *(kept private until initial engagement reports are sanitized and published)* against authorized range targets, verify detection and containment on **Parrot OS**, and publish sanitized pentest and DFIR case files into this repository.

### 4. Planned-State Screenshots & Pre-Push OPSEC Checklist

Before pushing planned-upgrade documentation and diagrams to GitHub, capture and sanitize planned-state visual proofs:

| Planned Asset | Target Path | Scope & Redaction Notes |
| :--- | :--- | :--- |
| **Target Architecture Diagram** | `assets/architecture/aegis-seg-architecture.png` | Shows OPNsense `802.1Q` VLANs (`MGMT`, `OFFENSE`, `SECOPS`), expanded Pelican/Wings servers, and isolated honeypot + Parrot OS telemetry flow. |
| **Planned OPNsense / VLAN Policy** | `assets/screenshots/05-opnsense-vlan-policy.png` | Captures staged OPNsense VLAN/interface rules and `OFFENSE` WAN block policy; redact all real public, home, and Tailscale IPs and hostnames. |
| **Planned Honeypot & Multi-Server View** | `assets/screenshots/06-honeypot-pelican-layout.png` | Captures staged honeypot telemetry layout and multi-server Pelican/Wings RBAC view; redact all tokens, emails, IPs, and hostnames. |

- **OPSEC Check Before Push:** Scan all files for real Tailscale/VPS/home IPs, hostnames, API keys, and private keys, and visually inspect every PNG for unredacted details prior to committing and pushing.

### 5. Execution Sequence

1. **Hardware & Topology Prep:** Finalize OPNsense appliance placement, `802.1Q` VLAN IDs, and upgraded VPS specs/IP.
2. **VPS & Honeypot Rollout:** Provision the upgraded VPS (`Pelican`, `Wings`, `CyberLab`, and isolated honeypot) and verify `UFW`, `iptables DOCKER-USER`, and `Tailscale` rules.
3. **Repository Update & Push:** Clone `LuiyTheNinja/Aegis-Seg` into `Ubuntu WSL2` (`Main`), add the planned-state screenshots and updated `README.md` / `docs/`, run the leak check, and push to `origin/main`.

---

## Author

**James Cooper** (`LuiyTheNinja`)  
Data Center Technician (L4 DCO) & Security Engineer | Defense-in-Depth, Network Segmentation, Telemetry & Offensive/Defensive Validation  
GitHub: [`https://github.com/LuiyTheNinja`](https://github.com/LuiyTheNinja)

### Certifications & Credentials
- **AWS Certified Cloud Practitioner (`CLF-C02`)**
- **CompTIA Network+**
- **CompTIA Security+**
- **ISC2 Certified in Cybersecurity (`CC`)**
- **Google Cybersecurity Certificate** & **Google Bits and Bytes of Networking Certificate**
- **Cisco Networking Academy — Introduction to Cybersecurity**

### Core Focus Areas & Lab Stack
- **Infrastructure & Segmentation:** Linux server administration, Docker & container isolation, `UFW` & `iptables DOCKER-USER`, `802.1Q` VLANs, Cisco routing/switching (`Catalyst 3750` / `2950` / `2800`), `Proxmox VE` / `Dell PowerEdge`, and `Tailscale` mesh networking.
- **Offensive & Defensive Validation:** `Kali Linux`, `Parrot OS` out-of-band telemetry & DFIR, `Suricata`, `Wazuh`, `Grafana` / `Loki` / `Prometheus` / `Cowrie`, RBAC & 2FA enforcement, and `Aegis-Strike` attack-path validation.
- **Automation & Tooling:** Python, Bash, PowerShell, C++20, Rust, SQL/KQL, and Terraform.
