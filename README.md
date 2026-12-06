# Aegis-Seg: Zero-Trust Segmented Homelab, Attack/Defense Range & Least-Privilege Infrastructure

![Aegis-Seg Full Architecture](assets/architecture/aegis-seg-architecture.png)

A defense-in-depth infrastructure and security validation range engineered around strict network segmentation, OS role separation, centralized telemetry, blast-radius containment, and zero-trust least-privilege access control.

---

## Table of Contents
1. [Architecture & OS Role Separation](#architecture--os-role-separation)
2. [Defense-in-Depth Security Controls](#defense-in-depth-security-controls)
3. [Infrastructure Design & Hardware Layout](#infrastructure-design--hardware-layout)
4. [Pentest Reports & Offensive Engagements](#pentest-reports--offensive-engagements)
5. [Blue Team Investigations & DFIR Case Logs](#blue-team-investigations--dfir-case-logs)
6. [Implementation Roadmap & Weekend Execution Plan](#implementation-roadmap--weekend-execution-plan)
7. [Lessons Learned](#lessons-learned)
8. [Repository Layout](#repository-layout)

---

## Architecture & OS Role Separation

| Host / Zone | Role & Primary Responsibility | Network & Egress Policy |
| :--- | :--- | :--- |
| **Ubuntu Server** *(Management Plane)* | Master management host, container orchestration, and standard baseline connectivity. No offensive tooling installed. | Restricted management access; hardened SSH (key-only, root disabled) and baseline services only. |
| **Kali Linux** *(Dedicated Attack Host)* | Dedicated offensive security, vulnerability validation, and red-team attack simulation machine. | **External internet egress blocked** (`DROP` outbound WAN) to contain blast radius if compromised; permitted only toward authorized internal lab targets. |
| **Parrot OS** *(SecOps, Telemetry & DFIR Hub)* | Adversarial simulation, live stack observability, centralized log aggregation, and digital forensics investigation. | Receives syslog/journald and firewall telemetry from hosts/services across zones for real-time correlation and timeline reconstruction. |
| **Isolated Service Zone** *(Prod / Dev Workloads)* | Hosts the **Cybersecurity/Linux/Networking Learning Platform**, **PocketFlow Budget**, and **Unreal Engine 5.8.1** dev/multiplayer environment. | Isolated on dedicated Docker/VLAN boundaries; shielded from unauthorized lateral movement and external exposure. |
| **Game Server Zone** *(Pelican + Arma Reforger)* | Dedicated **Arma Reforger** game server managed via **Pelican Panel**. | Accessible strictly over **Tailscale** mesh VPN with strong password policy, mandatory TOTP **2FA**, and single-server least-privilege RBAC. |

---

## Defense-in-Depth Security Controls

* **Blast-Radius Containment (Egress Filtering):** The offensive cybersecurity lab cannot initiate external outbound connections. Any simulated payload, misconfigured tool, or compromised test target stays strictly trapped inside the lab boundary.
* **Centralized Telemetry & Forensics on Parrot OS:** Host authentication logs, firewall drop events, and application telemetry stream back to **Parrot OS**, enabling live stack monitoring during **Kali Linux** simulations and reproducible digital forensics investigations.
* **Workload Micro-Segmentation:** Higher-trust applications—including the learning platform, **PocketFlow Budget**, and **Unreal Engine 5.8.1** development/testing stack—run on isolated networks separated from the offensive range.
* **Zero-Trust Delegated Administration:** The **Arma Reforger** operator must authenticate through **Tailscale** before reaching the **Pelican** web interface. Inside Pelican, permissions are scoped *exclusively* to Arma Reforger server controls—denying access to adjacent game servers, host OS shells, or global administrative settings—enforced alongside strong password complexity and **2FA**.

---

## Infrastructure Design & Hardware Layout

| Physical Rack & Patch Panel Topology | Hardwired Switch Uplinks & Segmentation |
| :---: | :---: |
| ![Rack and Patch Panel](assets/photos/01-rack-and-patch-panel-layout.jpg) | ![Switch Uplinks](assets/photos/02-switch-hardwired-uplinks.jpg) |
| *Enclosed rack layout with structured cabling and labeled patch runs.* | *Hardwired Cat6/Cat6A switch uplinks enforcing physical/VLAN separation.* |

![Aegis-Seg Zero-Trust Network & VLAN Architecture](assets/architecture/aegis-seg-architecture.png)

### Live Containment & Access Proof
| Security Control | Verification Artifact |
| :--- | :--- |
| **Kali WAN Egress Containment (`DROP outbound`)** | ![Kali Egress Drop](assets/screenshots/kali-egress-drop-proof.png) |
| **Parrot OS Centralized Telemetry Hub** | ![Parrot Syslog Stream](assets/screenshots/parrot-syslog-stream.png) |
| **Tailscale Overlay + Pelican PoLP & 2FA** | ![Pelican RBAC Proof](assets/screenshots/pelican-polp-2fa.png) |

> **Full Design & Firewall Docs:** See [`docs/01-architecture-and-segmentation.md`](docs/01-architecture-and-segmentation.md) and [`docs/02-egress-containment-and-workload-isolation.md`](docs/02-egress-containment-and-workload-isolation.md).

---

## Pentest Reports & Offensive Engagements

Structured red-team simulations executed from **Kali Linux** and **Parrot OS** against authorized lab targets, complete with executive summaries, attack paths, MITRE ATT&CK mappings, and remediation validation.

| Report ID | Date | Target Scope | Attack Vector / Focus | Status | Report Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PT-2026-001` | 2026-11 | Lab Web & Auth Surface | Credential bruteforce, session hardening & WAF/Fail2Ban validation | Remediated | [`reports/pentests/PT-2026-001-web-auth-validation.md`](reports/pentests/PT-2026-001-web-auth-validation.md) |
| `PT-2026-002` | 2026-11 | Inter-Zone Egress & Pivot | Lateral movement attempt from Kali lab into Isolated Service Zone | Blocked / Verified | [`reports/pentests/PT-2026-002-egress-and-pivot-test.md`](reports/pentests/PT-2026-002-egress-and-pivot-test.md) |
| `PT-2026-003` | 2026-12 | Pelican RBAC & API Boundary | Privilege escalation & cross-server access test as Arma Reforger subuser | Blocked / Verified | [`reports/pentests/PT-2026-003-pelican-polp-audit.md`](reports/pentests/PT-2026-003-pelican-polp-audit.md) |

---

## Blue Team Investigations & DFIR Case Logs

Incident response, telemetry correlation, and forensic timeline investigations conducted on **Parrot OS** using centralized logs and packet captures.

| Case ID | Date | Trigger / Alert Source | Investigation Summary & Forensic Artifacts | Outcome | Case File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `IR-2026-001` | 2026-11 | Parrot Log Collector (`auth.log`) | Correlated simulated SSH/HTTP bruteforce bursts from Kali against firewall drop counters | Tuned Fail2Ban & alert thresholds | [`reports/blue-team/IR-2026-001-auth-burst-correlation.md`](reports/blue-team/IR-2026-001-auth-burst-correlation.md) |
| `IR-2026-002` | 2026-11 | Egress Firewall Drop Alert | Investigated outbound DNS/HTTPS probe originating from offensive range | Confirmed zero external leak; documented PCAP & SHA-256 hash | [`reports/blue-team/IR-2026-002-lab-egress-containment-audit.md`](reports/blue-team/IR-2026-002-lab-egress-containment-audit.md) |
| `IR-2026-003` | 2026-12 | Tailscale & Pelican Audit Log | Audited delegated operator session, 2FA challenge logs, and scoped API calls | Verified strict PoLP compliance | [`reports/blue-team/IR-2026-003-tailscale-pelican-session-audit.md`](reports/blue-team/IR-2026-003-tailscale-pelican-session-audit.md) |

---

## Implementation Roadmap & Weekend Execution Plan

### Phase 1: Repository Initialization & Visual Proof Capture
- [x] Finalize architecture diagram (`assets/architecture/aegis-seg-architecture.png`)
- [ ] Capture and redact terminal screenshots across **Ubuntu**, **Kali Linux**, and **Parrot OS**
- [ ] Capture and redact **Pelican** least-privilege role and **Tailscale** 2FA enforcement screenshots
- [ ] Run `./scripts/opsec-redact-check.sh` to verify zero leaked IPs, emails, or tokens

### Phase 2: Documentation & Sanitized Configs
- [ ] Publish sanitized firewall rules (`configs-sanitized/firewall/`) proving Kali egress containment
- [ ] Publish sanitized log-forwarding configs (`configs-sanitized/logging/`) showing telemetry flow to **Parrot OS**
- [ ] Publish sanitized Tailscale ACL & Pelican RBAC JSON (`configs-sanitized/access-control/`)

### Phase 3: Initial Pentest & Blue Team Case Write-Ups
- [ ] Complete `PT-2026-001` through `PT-2026-003` markdown reports using standardized templates
- [ ] Complete `IR-2026-001` through `IR-2026-003` forensic timelines with SHA-256 artifact hashes
- [ ] Pin `aegis-seg` to GitHub profile and link live in LinkedIn & Resume

---

## Lessons Learned

* **Contain Egress Before Running Offensive Tools:** Blocking outbound internet traffic on the **Kali Linux** lab guarantees that misconfigured exploits or compromised targets cannot phone home or touch external networks.
* **Centralize Logs on Parrot OS Before Testing:** Shipping syslog, auth, and firewall logs into **Parrot OS** turns simulated attacks into immediate blue-team detection and forensic timeline exercises.
* **Separate Management, Offense, SecOps, and Production:** Keeping **Ubuntu** (management), **Kali** (attacks), **Parrot OS** (monitoring/DFIR), and isolated apps (**Learning Platform**, **PocketFlow Budget**, **Unreal Engine 5.8.1**) decoupled eliminates accidental cross-talk.
* **Pair Network Identity with RBAC & 2FA:** Requiring **Tailscale** before **Pelican** even loads—combined with single-server RBAC, strong passwords, and **2FA**—closes off lateral movement for delegated operators.

---

## Repository Layout

```text
aegis-seg/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 01-architecture-and-segmentation.md
│   ├── 02-egress-containment-and-workload-isolation.md
│   ├── 03-parrot-telemetry-and-forensics.md
│   └── 04-least-privilege-pelican-and-tailscale.md
├── reports/
│   ├── pentests/
│   │   ├── TEMPLATE-pentest-report.md
│   │   ├── PT-2026-001-web-auth-validation.md
│   │   ├── PT-2026-002-egress-and-pivot-test.md
│   │   └── PT-2026-003-pelican-polp-audit.md
│   └── blue-team/
│       ├── TEMPLATE-blue-team-investigation.md
│       ├── IR-2026-001-auth-burst-correlation.md
│       ├── IR-2026-002-lab-egress-containment-audit.md
│       └── IR-2026-003-tailscale-pelican-session-audit.md
├── configs-sanitized/
│   ├── firewall/
│   ├── logging/
│   └── access-control/
├── scripts/
│   ├── verify-isolation.sh
│   ├── collect-proof-bundle.sh
│   └── opsec-redact-check.sh
└── assets/
    ├── architecture/
    ├── screenshots/
    └── photos/
```
