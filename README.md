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

---

## Architectural Readout & Security Rationale

Every tier in `assets/architecture/aegis-seg-architecture.png` enforces a strict trust boundary so compromise or misconfiguration in one plane cannot pivot into adjacent systems:

### Tier 1 — Operator Workstations & Out-of-Band SecOps
* **Ubuntu WSL2 (`Main` Management Plane):** Sole administrative control host using `ed25519` key-only SSH, local port-forwarding tunnels, and the `cyberlab-ctl` lifecycle CLI. Keeping offensive tools off this plane prevents compromised scripts from harvesting admin SSH keys or credentials.
* **Kali Linux WSL2 (Red-Team / Attacker Node):** Dedicated exclusively to offensive validation against authorized CyberLab targets, isolated from management SSH agent sockets and production controls.
* **Travel Router Stateful Firewall:** Sits upstream of the SecOps station and enforces a stateful ingress policy—permitting inbound log/telemetry streams **only** from WSL2 Ubuntu and hardened VPS peers while dropping all other unsolicited inbound traffic.
* **Parrot OS SecOps Laptop (Out-of-Band Monitoring & DFIR):** Operates independently behind the travel router to run `tcpdump`/`tshark` packet captures, verify WireGuard mesh state, and ingest logs out-of-band.

### Tier 2 — Encrypted WireGuard Overlay Mesh (`Tailscale CGNAT 100.64.0.0/10`)
* **Identity-Bound Overlay Transport:** Eliminates public exposure of SSH (`22`), Pelican Panel (`8080`), Wings API (`8443`), and CyberLab endpoints (`3000`, `4566`, `8081–8083`).
* **Peer Role Segregation:**
  * **Admin Peer (`100.64.10.10`):** Full administrative SSH, panel management, and CyberLab range access.
  * **Parrot SecOps Peer (`100.64.10.20`):** Out-of-band telemetry, packet audit, and CyberLab inspection paths.
  * **Delegated Subusers (`Rivers & Shep` — `100.64.20.30`):** Permitted strictly to the Pelican web panel and assigned game console with mandatory TOTP 2FA; blocked at the packet filter from CyberLab ports and host SSH.

### Tier 3A & 3B — Public Perimeter (`192.0.2.1`) & Hardened Remote VPS (`100.64.10.1`)
* **Untrusted Public Internet (3A):** Public players connect **only** on dedicated UDP gameplay ports; all external probes to SSH, Panel, Wings, or CyberLab are dropped at `UFW`.
* **Host `UFW` + `iptables DOCKER-USER` (`tailscale0`):** Inspects `tailscale0` source IPs before packets reach Docker bridges—permitting Admin and Parrot peers into CyberLab ports while dropping subusers and blocking lateral bridge pivoting (`virbr-lab` -> Production `DROP`).
* **Production Hosting Plane (Docker):** Runs `/srv/pelican` (`:8080`) and Wings (`:8443`) bound to Tailscale with single-server RBAC, strong passwords, mandatory 2FA, and an automated `systemd` watchdog.
* **Isolated CyberLab Bridge (`172.28.0.0/24`):** Hosts ephemeral targets (`LocalStack AWS :4566`, `OWASP Juice Shop :3000`, `DVWA :8081`, `CyberChef :8082`, `Httpbin SSRF :8083`) spun up on demand via `cyberlab-ctl`.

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

* **Docker-Aware Packet Enforcement (`DOCKER-USER`):** Enforces source-IP filtering directly in `iptables DOCKER-USER` on `tailscale0` so container port mappings cannot bypass host firewall policies.
* **Out-of-Band Telemetry & Forensics on Parrot OS:** Host authentication logs, firewall drop events, and mesh telemetry stream behind a stateful travel router to **Parrot OS**, enabling independent verification during **Kali Linux** simulations.
* **Workload Micro-Segmentation:** Ephemeral CyberLab targets (`172.28.0.0/24`) run on an isolated Docker bridge separated from the production Pelican/Wings plane with inter-bridge forwarding blocked.
* **Zero-Trust Delegated Administration:** Delegated game server operators (**Rivers** and **Shep**) authenticate through **Tailscale** before reaching **Pelican**, where permissions are scoped *exclusively* to their assigned server controls alongside mandatory **2FA**.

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
| `PT-2026-001` | 2026-11 | Lab Web & Auth Surface | Credential bruteforce, session hardening & WAF/Fail2Ban validation | Remediated | [`reports/pentests/PT-2026-001-web-auth-validation.md`](reports/pentests/PT-2026-001-web-auth-validation.md) |
| `PT-2026-002` | 2026-11 | Inter-Zone Egress & Pivot | Lateral movement attempt from Kali lab into Isolated Production Zone | Blocked / Verified | [`reports/pentests/PT-2026-002-egress-and-pivot-test.md`](reports/pentests/PT-2026-002-egress-and-pivot-test.md) |
| `PT-2026-003` | 2026-12 | Pelican RBAC & API Boundary | Privilege escalation & cross-server access test as delegated subuser | Blocked / Verified | [`reports/pentests/PT-2026-003-pelican-polp-audit.md`](reports/pentests/PT-2026-003-pelican-polp-audit.md) |

---

## Blue Team Investigations & DFIR Case Logs

| Case ID | Date | Trigger / Alert Source | Investigation Summary & Forensic Artifacts | Outcome | Case File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `IR-2026-001` | 2026-11 | Parrot Log Collector (`auth.log`) | Correlated simulated SSH/HTTP bruteforce bursts from Kali against firewall drop counters | Tuned Fail2Ban & alert thresholds | [`reports/blue-team/IR-2026-001-auth-burst-correlation.md`](reports/blue-team/IR-2026-001-auth-burst-correlation.md) |
| `IR-2026-002` | 2026-11 | Egress Firewall Drop Alert | Investigated outbound DNS/HTTPS probe originating from offensive range | Confirmed zero external leak; documented PCAP & SHA-256 hash | [`reports/blue-team/IR-2026-002-lab-egress-containment-audit.md`](reports/blue-team/IR-2026-002-lab-egress-containment-audit.md) |
| `IR-2026-003` | 2026-12 | Tailscale & Pelican Audit Log | Audited delegated operator session, 2FA challenge logs, and scoped API calls | Verified strict PoLP compliance | [`reports/blue-team/IR-2026-003-tailscale-pelican-session-audit.md`](reports/blue-team/IR-2026-003-tailscale-pelican-session-audit.md) |

---

## Implementation Roadmap & Future Enhancements

### Phase 1: Repository Initialization & Visual Proof Capture
* [x] Finalize vector architecture diagram (`assets/architecture/aegis-seg-architecture.png`)
* [x] Capture and redact terminal screenshots across **Ubuntu**, **VPS Firewall**, **CyberLab**, and **Parrot OS**
* [x] Capture and redact **Pelican** least-privilege role and **Tailscale** 2FA enforcement screenshots (`Rivers` & `Shep`)
* [x] Verify zero leaked IPs, hostnames, or tokens prior to public push

### Phase 2: Documentation & Sanitized Configs
* [ ] Publish sanitized firewall rules (`configs-sanitized/firewall/`) proving `DOCKER-USER` & `UFW` containment
* [ ] Publish sanitized log-forwarding configs (`configs-sanitized/logging/`) showing telemetry flow to **Parrot OS**
* [ ] Publish sanitized Tailscale ACL & Pelican RBAC JSON (`configs-sanitized/access-control/`)

### Phase 3: Hardware Perimeter Upgrade & Continuous Red-Teaming
* [ ] **OPNsense Hardware Firewall & 802.1Q VLAN Segmentation:** Deploy OPNsense upstream of the local operator and lab environment to enforce stateful inter-VLAN default-deny policies (`MGMT`, `OFFENSE`, `SECOPS`, `PROD`) and an explicit outbound WAN kill-switch for offensive testing interfaces.
* [ ] **Ongoing Adversarial Validation via [`LuiyTheNinja/Aegis-Strike`](https://github.com/LuiyTheNinja/Aegis-Strike):** Integrate automated attack-path validation and red-team exercises against the isolated CyberLab range using **Aegis-Strike** *(repository kept private during initial attack-path execution; sanitized pentest reports, PCAPs, and remediation findings will be published directly into `reports/pentests/` and `reports/blue-team/` upon completing the first engagement)*.

---


## Lessons Learned

* **Filter Docker Traffic in `DOCKER-USER`, Not Just `UFW`:** Standard `UFW` `INPUT` rules do not stop forwarded packets destined for published Docker ports; anchoring peer allowlists in `iptables DOCKER-USER` closes that gap cleanly.
* **Centralize Logs Behind a Stateful Boundary Before Testing:** Shipping logs into **Parrot OS** behind a travel router with explicit source allowlists turns every offensive test into an immediate blue-team detection exercise.
* **Separate Management, Offense, SecOps, and Production:** Keeping **Ubuntu WSL2** (management), **Kali WSL2** (attacks), **Parrot OS** (monitoring/DFIR), and production game servers decoupled eliminates accidental cross-talk.
* **Pair Network Identity with RBAC & 2FA:** Requiring **Tailscale** before **Pelican** even loads—combined with single-server RBAC, strong passwords, and **2FA**—closes off lateral movement for delegated operators.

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
