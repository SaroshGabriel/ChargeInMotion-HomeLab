# ChargeInMotion HomeLab

> A single Raspberry Pi 4, self-hosting a full stack of services behind
> Cloudflare and single-sign-on — reachable from anywhere, exposing nothing.

![Status](https://img.shields.io/badge/status-live-00ff88)
![Host](https://img.shields.io/badge/host-Raspberry%20Pi%204-c51a4a?logo=raspberrypi&logoColor=white)
![OS](https://img.shields.io/badge/OS-Raspberry%20Pi%20OS%20%C2%B7%20Bookworm-c51a4a?logo=raspberrypi&logoColor=white)
![Orchestration](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)
![Access](https://img.shields.io/badge/ingress-Cloudflare%20Tunnel-f38020?logo=cloudflare&logoColor=white)
![Auth](https://img.shields.io/badge/SSO-Authelia-1f2d3d)
![License](https://img.shields.io/badge/license-MIT-blue)

> ***One Pi to control them all*** *— and in the network, bind them.*

This repo is the **public, sanitized** reference for my homelab — the architecture,
the stack, the design decisions, and the things that broke and taught me something.
It is intentionally **not** a copy-paste deployment: no IPs, ports, hostnames,
tunnel IDs, or auth rules live here (see [What's In / What's Out](#whats-in--whats-out)).

---

## Why I Built This

I wanted one always-on box that I actually *own* — somewhere to run my own DNS,
keep my passwords, host my résumé and projects, and watch over the whole thing —
without renting a VPS or punching holes in my router. The Pi sips power, the
domain rides on a Cloudflare Tunnel (so there are **no inbound ports open** on my
home network), and a single login guards everything that should be private.

It started as "I'll just run Pi-hole" and grew, one weekend at a time, into a
small but real platform. Most of what I know about Linux, Docker, DNS, reverse
proxies, and backups, I learned by breaking this and fixing it.

---

## Hardware

The whole stack runs on one small, well-cooled, battery-backed Pi — built to be
an always-on appliance rather than a desk toy.

| Part | Detail |
|------|--------|
| **Compute** | Raspberry Pi 4 Model B (4 GB) |
| **OS** | Raspberry Pi OS 64-bit (Bookworm), headless |
| **Case / cooling** | Aluminium heatsink-armour case (passive) + dual fans (5V, always-on for now) |
| **Power / UPS** | Waveshare UPS HAT (B) with 2× Samsung 18650 Li-ion cells — rides out brief outages |
| **Storage** | microSD (root) + USB-attached drives for media and backups |

> The UPS HAT keeps the Pi alive through short power cuts so services and the DNS
> resolver don't drop every time the mains flickers.

---

## Initial Requirements

| # | I wanted… | Outcome |
|---|-----------|---------|
| 1 | Always-on, low-power host | ✅ Raspberry Pi 4 (4 GB), ~few watts idle |
| 2 | Reach services remotely without opening router ports | ✅ Cloudflare Tunnel (outbound-only) |
| 3 | Survive home CGNAT / dynamic IP | ✅ Tunnel makes the public IP irrelevant |
| 4 | One login for private services | ✅ Authelia SSO, 2FA on the sensitive ones |
| 5 | Network-wide ad-blocking + my own resolver | ✅ Pi-hole + Unbound (recursive) |
| 6 | Self-hosted password manager | ✅ Vaultwarden |
| 7 | A dashboard + real uptime monitoring | ✅ Homepage + Uptime Kuma |
| 8 | Everything reproducible as code | ✅ Docker Compose per service, in git |
| 9 | Backups I actually trust | ✅ 3-tier pipeline incl. encrypted offsite |
| 10 | Private remote shell into the box | ✅ Tailscale mesh + key-only SSH |
| 11 | Know when a disk is filling up | ✅ Threshold alerts to my phone |
| 12 | Ride out brief power cuts | ✅ Waveshare UPS HAT (B), 2× 18650 cells |

---

## Architecture

Two paths reach the same services — the public one through Cloudflare, and a
private one over the mesh VPN. Everything funnels through a reverse proxy, and
anything private is gated by SSO before it ever hits a container.

```
                          ┌─────────────────────────┐
        Internet ───────▶ │  Cloudflare (DNS + WAF)  │
                          └────────────┬────────────┘
                                       │  tunnel (outbound only,
                                       │           no open ports)
                                       ▼
   Tailscale mesh ───▶  ┌──────────────────────────────┐
   (private remote)     │        Reverse Proxy         │
                        └───────────────┬──────────────┘
                                        │
                                        ▼
                              ┌───────────────────┐
                              │   Authelia (SSO)  │  ◀── gate for private services
                              └─────────┬─────────┘
                                        │
            ┌───────────────────────────┼───────────────────────────┐
            ▼                           ▼                           ▼
       ┌─────────┐                 ┌─────────┐                 ┌─────────┐
       │  Infra  │                 │  Apps   │                 │  Media  │
       │ DNS ·   │                 │ tools · │                 │ media   │
       │ monitor │                 │ files · │                 │ server  │
       │ dash    │                 │ notes   │                 │         │
       └─────────┘                 └─────────┘                 └─────────┘

   Local DNS path:  device ──▶ Pi-hole (+ Unbound recursive) ──▶ reverse proxy
```

**Request flow (public):** Internet → Cloudflare edge (TLS terminates here) →
Tunnel → reverse proxy → (Authelia if private) → service.
**Request flow (local):** device → Pi-hole DNS → reverse proxy → service.

> *The tunnel is outbound-only. There is no inbound port. There is no spoon.*

---

## Stack

Grouped by what each piece *does* rather than where it runs. All services are
containerised with Docker Compose unless noted.

| Layer | Service | Role |
|-------|---------|------|
| **Ingress / proxy** | Cloudflare Tunnel | Outbound-only ingress; no open ports at home |
| | Nginx Proxy Manager | Reverse proxy + TLS for every service |
| **Identity** | Authelia | Single sign-on; 2FA for sensitive services |
| | Vaultwarden | Self-hosted password manager |
| **DNS** | Pi-hole | Network-wide ad-blocking + local DNS — *"YOU SHALL NOT PASS"* to every tracker packet |
| | Unbound | Recursive resolver upstream of Pi-hole |
| **Observability** | Uptime Kuma | Service uptime monitoring + alerts |
| | Homepage | Single-pane service dashboard |
| | Glances | Host resource monitoring |
| | Scrutiny | Disk S.M.A.R.T. health |
| **Management** | Portainer | Docker management UI |
| | socket-proxy | Hardened, read-only Docker socket access |
| | Watchtower | Automated container image updates |
| **Apps** | Jellyfin | Media server |
| | PairDrop | Local-network file transfer |
| | IT-Tools | Developer utility belt |
| | Changedetection | Website change monitoring |
| **Sites** | Portfolio / Résumé | Static personal sites |

---

## Design Decisions — Why X over Y

- **Cloudflare Tunnel over port-forwarding.** My ISP uses CGNAT and the home IP
  changes; a tunnel sidesteps both and keeps the router with **zero inbound
  ports open**. TLS terminates at Cloudflare's edge.
- **Authelia in front, public by exception.** Default posture is "locked": every
  service sits behind SSO, and only deliberately public pages (portfolio, résumé,
  a couple of open apps) get an explicit bypass. Easier to reason about than
  opting-in per service.
- **Pi-hole + Unbound over a public resolver.** Pi-hole gives ad-blocking and
  local names; Unbound makes resolution genuinely recursive instead of trusting
  an upstream. (Tradeoff: DNS is now a single point of failure — clients keep a
  public fallback so the house doesn't lose internet if the Pi reboots.)
- **Docker Compose per service over one mega-file.** Each service is its own
  folder and compose file, started independently. Easier to update, debug, and
  reason about than one giant stack.
- **Tailscale for admin, Cloudflare for the public.** Management (SSH, raw admin
  UIs) happens over the private mesh; only intended services face the internet.

---

## Backups

A three-tier pipeline, automated and verified — because a homelab without
restores is just a hobby waiting to lose data. *A backup you've never restored
is just a rumor. Do, or do not — there is no "I think it backed up."*

```
Tier 1  ·  Local        → weekly full snapshots on attached storage (fast restore)
Tier 2  ·  Remote mirror → pushed over the private mesh to a second machine's disk
Tier 3  ·  Offsite       → GPG-encrypted secrets bundle to a private git remote
```

- Config and compose files live in git; secrets are **never** committed
  (encrypted separately).
- Restores are documented in a runbook so recovery is a checklist, not a panic.

---

## Lessons Learned

### The Pi that kept "going down" (but never did)

For days, monitoring screamed that everything was offline — then fine a minute
later. Not haunted. Two ordinary problems in costume.

1. **A kernel flag (`cgroup_disable=memory`) crippled Docker's memory
   accounting.** `dockerd`/`containerd` fell back to degraded bookkeeping and
   burned 100%+ CPU while containers sat idle — baseline load ~2.4 on a 4-core
   Pi. Any nudge (a backup, a download) spiked it past 4 and the network
   stuttered, so the monitor saw "down." The tell: `docker stats` showing
   `0B / 0B` memory for every container. **Fix:** re-enable the memory cgroup on
   the kernel command line; settled load dropped under 1.0.
2. **A leftover dynamic-DNS service respawned a container every 5 minutes.** It
   tried to set an A-record for a name already served by a CNAME via the tunnel —
   impossible, so it failed forever, hammered the API, and spawned endless
   randomly-named containers. **Fix:** disable the redundant service; revoke its
   unused token.

**Takeaways:** read the *symptom* before suspecting hardware (`throttled=0x0`
meant power/thermals were fine the whole time); high load with `0% iowait` is CPU
pressure, not a dying disk; and retire automation the moment it's superseded.

---

## Repository Structure

```
chargeinmotion-homelab/
├── README.md            ← you are here
├── docs/
│   └── architecture.md  ← deeper sanitized notes + the ASCII map
└── .github/
```

> The private repo that actually runs this lab (real compose files, configs,
> scripts) is **not** public. This repo is documentation only.

---

## What's In / What's Out

**In (safe to share):** architecture pattern · the service stack by name · design
rationale · backup *concept* · postmortems & lessons · general security posture.

**Out (deliberately omitted):** all IP addresses (LAN + mesh) · per-service ports
· exact subdomains · the tunnel ID · GPG key fingerprints · which services are
1FA vs 2FA vs open · SSH usernames/ports/hardening specifics · backup paths and
schedules · any credential, token, or `.env`.

If you're building your own, the [Stack](#stack) and
[Design Decisions](#design-decisions--why-x-over-y) are the parts worth copying —
the rest is specific to my network and would only help someone attack it.

---

## Related Projects

- **Portfolio & résumé** — served from this lab at `chargeinmotion.dev`
- **archkj-dotfiles** — the Arch/Hyprland workstation that administers the lab
- **LinuxScripts** — assorted automation, some of it homelab-adjacent

---

## Disclaimer

This is my personal lab; it changes over time and the docs may lag reality.
Nothing here is a turnkey product — it's a learning log meant to be read, not
deployed verbatim. Fork the *ideas*, not the config.

---

## License

MIT — see [LICENSE](LICENSE).

## Author

**Sarosh (KJ)** · [github.com/ChargeInMotion](https://github.com/ChargeInMotion) · sarosh@chargeinmotion.dev
