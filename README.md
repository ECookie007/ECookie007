# Hi, I'm ECookie007 👋

**Solo engineer building self-hosted AI systems, polished mobile games, and automated media pipelines.**

I like software that runs reliably without a babysitter: explicit rules, small composable pieces, offline tests, measurable decisions, and human approval before anything irreversible happens.

[Portfolio site](https://ecookie007.github.io/cookieforge-pages/) · [GitHub](https://github.com/ECookie007) · [Email](mailto:cookieforge.studio@gmail.com)

---

## What I build

### Self-hosted AI orchestration

An always-on agent platform that routes work through reusable skills, bounded subagents, and an explicit **act / council / ask** autonomy gate.

- Skill library with scoped tools and offline test suites
- Bounded delegation with JSON hand-offs and verification gates
- Three-seat review council for risky decisions
- Watchdogs for health, backups, isolation, and memory hygiene
- Local-first stores: Git, SQLite, systemd, and plain Markdown
- **32 offline suites / 3,100+ tests** across the automation workspace

### Ironline Bastion — Android game

A portrait merge + wave tower-defense game built in plain JavaScript on HTML5 Canvas, wrapped with Capacitor for Android.

- Deterministic fixed-step simulation with seeded wave generation
- Four authored stages, Endless mode, Daily modifiers, bosses, curses, and Forge Runes
- **Tactical Orders** (Steady / Volley / Bulwark) for mid-wave risk/reward decisions
- Synthesized WebAudio score and combat layers, English + Turkish
- **366 game tests + 19 repo tests**, headless browser checks, balance snapshots, and a one-command signed release build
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

`Python` · `JavaScript` · `HTML5 Canvas` · `Android / Capacitor / Gradle` · `SQLite` · `systemd` · `FFmpeg` · `WebAudio` · `Git`

---

<sub>CookieForge Studio · building reliable systems, one verified commit at a time.</sub>
