# Hi, I'm ECookie007 👋

**IT Operations & Secure Infrastructure Specialist building reliable systems, polished mobile games, and automated media pipelines.**

I work at the intersection of IT operations, cloud/security fundamentals, and solo product engineering: explicit rules, small composable pieces, offline tests, measurable decisions, and human approval before anything irreversible happens.

[Portfolio site](https://ecookie007.github.io/cookieforge-pages/) · [LinkedIn](https://www.linkedin.com/in/emirkancetin/) · [GitHub](https://github.com/ECookie007) · [Email](mailto:cookieforge.studio@gmail.com)

---

## IT, cloud & security foundation

Ontario College Advanced Diploma in **Computer Systems Technology** from Seneca College (**3.6 GPA, with Honours**), with a **Computer and Network Security** background and hands-on experience across Linux and Windows support, networking, Azure fundamentals, access control, and security operations.

- **Certifications (39 total):** CompTIA A+, Network+, Security+, CIOS and CSIS stackable certifications; Microsoft Certified: Azure Fundamentals (AZ-900); Google Cybersecurity Specialization; Red Hat System Administration I (RH124); ServiceNow IT Leadership Professional Certificate; ISO 27001:2022-Compliant Cybersecurity; Microsoft/LinkedIn Career Essentials in Cybersecurity and Generative AI; Learning PowerShell.
- **Professional experience:** Technical Support Specialist at **Envysion, a Motorola Solutions Company** and **TEKsystems Canada Corp**; IT Technician at **Compugen Inc**; Security System Installer/Integrator at **RapIT Eye Security Integration Inc.**
- **Hands-on toolkit:** Linux/Red Hat administration, Windows Server/Active Directory, VLANs, DNS/DHCP, VPN, routing and switching, Azure, access control/ACL configuration, ISO-compliant imaging, ticketing/SLA support, PowerShell, Python, SQL and Bash.
- **Selected project:** Network Server Project on Azure (Sep–Dec 2021) — multiple VMs with mail, MariaDB, Apache, DNS and DHCP services, diagnosed with Wireshark/TCPdump and terminal tooling.
- **Community:** Volunteer with Turkish Society of Canada (2018–2020) and Seneca Student Federation (Sep–Dec 2019).
- **Peer recognition:** 69 accepted LinkedIn endorsements across 36 skills, including troubleshooting, IT support, cloud computing, data security, cryptography and access control.

---

## Engineering projects

### Self-hosted AI orchestration

An always-on agent platform that routes work through reusable skills, bounded subagents, and an explicit **act / council / ask** autonomy gate.

- Skill library with scoped tools and offline test suites
- Bounded delegation with JSON hand-offs and verification gates
- Three-seat review council for risky decisions
- Watchdogs for health, backups, isolation, and memory hygiene
- Local-first stores: Git, SQLite, systemd, and plain Markdown
- **33 offline suites / 3,192 tests** at last vault check

### Ironline Bastion — Android game

A portrait merge + wave tower-defense game built in plain JavaScript on HTML5 Canvas, wrapped with Capacitor for Android.

- Deterministic fixed-step simulation with seeded wave generation
- Four authored stages, Endless mode, Daily modifiers, bosses, curses, Forge Runes, and **Tactical Orders**
- Synthesized WebAudio score and combat layers, English + Turkish
- **366 game tests + 19 repo tests**, balance snapshots, headless browser checks, and a one-command signed release build
- Current build: **0.21.0 / versionCode 22**

### Automated media pipeline

A local production line for short-form video that turns content packs into staged, QA-checked renders.

- Script and beat-sheet packs with opening-audit validation
- Cooldown-aware asset library for B-roll, music, and SFX
- Render → QA → repair loop with capped CPU/RAM usage
- Per-channel analytics and audience feedback loops
- Publishing is staged; every upload waits for explicit approval

---

## How I work

- **Test the contract, not the demo.** Every skill and game subsystem ships with an offline test suite. A green pipeline has to exercise the real behaviour.
- **Make risk visible.** Irreversible actions are gated, spending is explicit, and generated portfolio content passes a redaction/leak check.
- **Measure before tuning.** The game's balance tables are exported from the engine, replayed by a bot simulator, and compared against target win-rate bands.
- **Keep the boring parts boring.** Plain files, deterministic simulation, small scripts, and release artifacts with checksums.

---

## Selected architecture

```mermaid
flowchart LR
  U[Goal] --> G{Autonomy gate}
  G -->|safe, local| S[Skill]
  G -->|risky| C[Council]
  G -->|spend / publish / host| H[Human approval]
  S --> V[Verification]
  C --> V
  V -->|pass| O[Outcome + record]
  V -->|fail| G
```

- **Orchestration:** skill router → bounded work orders → JSON hand-offs → verification gate
- **Game runtime:** fixed 1/60 s simulation → Canvas renderer → deterministic tests + balance export → signed Android build
- **Media:** content packs → asset picks → render/QA → staged channel hand-off

---

## Stack

`Python` · `JavaScript` · `HTML5 Canvas` · `Android / Capacitor / Gradle` · `SQLite` · `systemd` · `FFmpeg` · `WebAudio` · `Git` · `Linux` · `Azure` · `PowerShell` · `ServiceNow`

---

<sub>CookieForge Studio · building reliable systems, one verified commit at a time.</sub>
