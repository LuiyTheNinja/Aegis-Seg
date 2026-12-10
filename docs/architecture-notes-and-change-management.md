# Aegis-Seg: Architecture Notes, Lessons Learned & Zero-Downtime Change Control

## What Works Well in the Current Architecture

- **Real Blast-Radius & Pivot Controls:** Enforcing source-IP filtering directly in `iptables DOCKER-USER` on `tailscale0` alongside host `UFW` rules stops forwarded traffic to published container ports before it reaches Docker bridges. Keeping offensive tools off `Ubuntu WSL2` (`Main`) and isolating ephemeral `CyberLab` targets (`172.28.0.0/24`) from the production `Pelican` / `Wings` game server plane prevents lateral pivot paths across workloads.
- **Identity-Gated Access + Least Privilege:** Requiring **Tailscale** before exposing management or lab endpoints—paired with single-server RBAC, strong password requirements, and mandatory TOTP **2FA** for delegated operators (**Rivers** and **Shep**)—keeps subuser permissions scoped strictly to assigned game servers without SSH or host escalation paths.
- **Disciplined OPSEC & Scope Honesty:** Redacting real Tailscale CGNAT IPs, VPS hostnames, and credentials across `README.md` and `assets/` screenshots (`01`–`04`), removing unverified placeholder screenshots, keeping `Aegis-Strike` private during initial attack-path runs, and leaving pentest (`PT-2026-xxx`) and DFIR (`IR-2026-xxx`) tables clean until real engagements are documented preserves accuracy and operational security.

---

## Why Out-of-Band Monitoring on Parrot OS Is Effective

Running the **Parrot OS** SecOps node behind a stateful travel router with explicit source allowlists provides independent verification that in-band or co-located logging cannot match:

- **Tamper & Compromise Resistance:** Even if a host, game container, or lab target is stressed, misconfigured, or simulated against from **Kali Linux**, out-of-band telemetry and packet captures (`tcpdump` / `tshark`) remain anchored on an external node behind a stateful perimeter.
- **Clean Red/Blue Correlation:** Separating attack execution (**Kali Linux** / `Aegis-Strike`), target infrastructure (`CyberLab` / `Pelican` / `Wings`), and observation (**Parrot OS**) lets you compare firewall drops, auth events, and mesh socket states objectively without mixing test tooling onto the monitoring host.
- **Controlled Ingress:** Allowing inbound log and telemetry traffic on the travel router **only** from approved management and VPS peers—while dropping all other unsolicited inbound traffic—keeps the SecOps collector quiet and auditable.

---

## Lessons Learned

- **Filter Docker Traffic in `DOCKER-USER`, Not Only `UFW`:** Standard host `UFW` `INPUT` policies do not block forwarded packets destined for container port mappings; explicit `iptables DOCKER-USER` peer rules on `tailscale0` are essential.
- **Keep Management & Offense Strictly Separated:** Keeping `Ubuntu WSL2` (`Main`) dedicated to orchestration, `ed25519` SSH, and `cyberlab-ctl`—while keeping offensive tooling on `Kali Linux`—protects administrative keys and avoids accidental cross-talk.
- **Validate RBAC & 2FA Together:** Network segmentation over **Tailscale** works best when paired with per-server RBAC and mandatory **2FA** so delegated operators have neither network reachability nor application privileges outside their assigned scope.
- **Document Only Verified State:** Committing clean, sanitized proofs (`01`–`04` and `aegis-seg-architecture.png`) and leaving report rows empty until real tests run keeps the repository credible.

---

## Future Improvements & Planned Upgrades

- **OPNsense Hardware Perimeter & `802.1Q` VLANs:** Place an **OPNsense** appliance upstream of local workstations, the travel router, and switching/hypervisor infrastructure (`Cisco Catalyst 3750` / `2950`, `Dell PowerEdge R620` / `Proxmox VE`) to enforce default-deny inter-VLAN segmentation (`VLAN 10` `MGMT`, `VLAN 20` `OFFENSE` with a WAN kill-switch, `VLAN 30` `SECOPS`, `VLAN 40` `PROD_LAB`).
- **Expanding Pelican & Wings Game Servers:** Scale additional game server instances under **Wings** with per-container CPU/memory/disk limits, `systemd` watchdog supervision, and single-server RBAC + 2FA for delegated maintainers.
- **Isolated Honeypot Sensor:** Deploy a dedicated honeypot (aligned with the `sentinel-node` stack—such as **Cowrie** with **Prometheus / Grafana / Loki / Promtail**) in an isolated container/network namespace that shares no credentials or bridges with `Pelican`, `Wings`, or `CyberLab`, streaming events to **Parrot OS** / SIEM.
- **Planned-State Screenshots & `Aegis-Strike` Validation:** Add sanitized planned-state visual proofs (`05-opnsense-vlan-policy.png`, `06-honeypot-pelican-layout.png`, and updated `aegis-seg-architecture.png`) and publish sanitized pentest and DFIR reports once `Aegis-Strike` attack-path validation runs complete.
- **Sanitized Configs & Scripts:** Populate `configs-sanitized/` (`firewall/`, `logging/`, `access-control/`) and `scripts/` with repeatable, leak-free reference examples.

---

## Minimizing Downtime for Always-On Game Server Services

Because the **Pelican** / **Wings** game servers now run continuously as a service, apply a staged, low-downtime change workflow:

1. **Pre-Flight Check & Off-Peak Window:** Schedule maintenance during low player activity; verify active sessions/players, check `systemd` service/watchdog health, and confirm `UFW`, `iptables DOCKER-USER`, and **Tailscale** peer connectivity before making edits.
2. **Stage & Validate Out-of-Band First:** Test firewall/routing changes, `DOCKER-USER` rules, and `CyberLab` (`172.28.0.0/24`) or honeypot updates in isolated containers/namespaces first, watching logs and socket state on **Parrot OS**.
3. **Incremental Service Updates (No Bulk Restarts):** Apply changes one service or container at a time rather than restarting all game instances simultaneously—for example, updating `Pelican` panel/config or `CyberLab` independently of active **Wings** game containers unless a specific game instance requires a restart.
4. **Watchdog & Instant Rollback:** Keep `systemd` watchdog/auto-restart enabled on critical services, capture a quick pre-change backup of unit/compose/firewall configs, and revert immediately if health checks or Tailscale/game ports fail.
5. **Post-Change Verification & Repo Sync:** Confirm game server reachability, `DOCKER-USER` / `UFW` enforcement, and **Parrot OS** log flow; once verified, update `Aegis-Seg` docs/screenshots in a clean workspace, run the OPSEC leak scan, push to `origin/main`, and clean up local scratch files.
