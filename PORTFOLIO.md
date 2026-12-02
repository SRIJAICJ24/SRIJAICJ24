<div align="center">

# K SRIJAI · SK24

**Builder of AI-safety tools, evidence-first software, cross-platform apps and games.**

[LinkedIn](https://www.linkedin.com/in/srijai-kubendiran-3bb09134b/) ·
[GitHub @SRIJAICJ24](https://github.com/SRIJAICJ24) ·
[srijaikubu.24@gmail.com](mailto:srijaikubu.24@gmail.com)

</div>

---

## About me

I like building things that are **useful on day one and honest about their limits**.
My projects share a few habits:

- **Evidence over claims.** If a number is in my README, I measured it, and I say how.
- **Humans decide.** Where AI is involved, it proposes; a person approves.
- **Local-first.** No accounts, no cloud bill, no data leaving your machine unless you choose.
- **Honest status.** Every project lists what is tested, what is not, and what it does *not* do.

I work across the stack: Python and TypeScript services, Next.js web apps, Kotlin on Android,
C#/.NET on Windows, Unity for games, and Web Audio for real-time sound.

---

## Projects at a glance

| Project | One line | Stack | Status |
|---|---|---|---|
| 🛡️ [**TaintTrail**](https://github.com/SRIJAICJ24/tainttrail) | Runtime security for AI coding agents | Python, MCP, Claude Code hooks | v0.5.1 alpha · open source |
| 🔎 [**GoPilot**](https://github.com/SRIJAICJ24/gtmos-) | Evidence-backed account research & scoring | TypeScript, Python, Next.js | 540 tests · MIT |
| 🎮 **Cockpit One** | Phone → controller, wheel or race dash for PC games | Kotlin, C# / .NET 10 | Alpha · private |
| 🤹 **Belly Bash** | One-button 3D physics party brawler | Unity 6, C#, URP | Android v2.2 + PC · private |
| 💼 **CareerPilot AI** | Evidence-grounded AI job-search OS | Next.js 15, Supabase, Claude API | Phase 1 done · private |
| 🎸 **GeoShread** | Browser guitar instrument with physical modelling | JavaScript, Web Audio | Playable · private |
| 🏦 **Bank Network System** | Secure bank network simulation | Cisco Packet Tracer | Complete · academic |

---

## 🛡️ TaintTrail: security for AI agents

> *Your AI coding agent reads the internet. TaintTrail remembers what it read.*

**The problem.** AI coding agents read web pages, command output and tool results. Any of
that text can carry a hidden instruction. Worse, the agent can save it to memory and act on it
sessions later, for example by emailing your secrets somewhere.

**What I built.** A local runtime security gateway for Claude Code and MCP agents:

- **Taint tracking:** untrusted results are fingerprinted, and an outbound call carrying that text is held or blocked.
- **Quarantine ledger:** poisoned memory writes are held, and the taint comes back with them on recall in a later session.
- **Hard blocks, even in observe mode:** reading `~/.ssh`, `~/.aws`, `.env`; real secrets leaving the machine; the agent tampering with TaintTrail itself.
- **Worm and rug-pull detection:** self-replicating injections, and MCP tool descriptions that change after approval.
- **One-minute install:** `pipx install` + `tainttrail setup`, no admin rights, fully reversible.

**Measured, not claimed.**

| Metric | Result |
|---|---|
| Real tool calls in a month of enforce mode | 4,777, of which only **0.5%** were interrupted |
| Replay of 6,455 earlier calls | 1.3% flagged |
| Hook latency (p50, Windows) | ~6.5–8.4 ms |
| Red-team simulator | 100/100 |
| Automated tests | 640+ on Windows, macOS and Linux CI |

**Stack:** Python 3.11–3.13, background daemon, Claude Code hooks, MCP proxy, GitHub Actions.

---

## 🔎 GoPilot: know which companies are worth contacting

> *Find out which companies are worth contacting, why, and how sure you can be.*

**The problem.** Sales tools guess. They mix up companies with similar names, invent numbers,
and score a company as a "poor fit" just because its website was down.

**What I built.** An open-source tool that, for each company on your list:

1. **Reads** the company's own homepage, about, careers and news pages.
2. **Checks identity**, throwing out evidence about a *different* company with a similar name.
3. **Scores** Fit, Intent and Confidence with plain, inspectable arithmetic.
4. **Admits gaps**: missing data shows as "Not determined", never a fake zero.
5. **Writes a brief** where every sentence links to its source, plus a draft message only when the evidence supports one.
6. **Waits for you**: nothing is ever sent automatically.

**Highlights:** 540 passing tests · runs with `npx gopilot -y` · no API keys, no AI bill ·
usable from AI agents through MCP · MIT licensed.

**Stack:** TypeScript, Next.js, Python API, Node CLI, MCP server.

---

## 🎮 Cockpit One: your phone is the controller

> *Your controller. Your way. Play together.*

Turns an Android phone into a gamepad, a tilt steering wheel or a race dashboard for games on a
Windows PC, over your own Wi-Fi. No account, no cloud, no ads.

- **Pairing:** one-time QR plus a 6-digit code, approved on the PC, with automatic reconnect and revoke.
- **Quick Play:** full gamepad with Xbox-, PlayStation- or Nintendo-style labels.
- **Tilt Racing:** tilt to steer, thumb pedals, gear paddles, handbrake.
- **Fusion Dashboard:** speed, gear, RPM and laps on the phone from Forza Horizon and F1 25 telemetry.
- **Party Room:** up to four phones as separate players.
- **Safety:** encrypted link, and all inputs released within about 150 ms if the connection drops.

**Stack:** Kotlin (Android), C# / .NET 10 (Windows), Windows `SendInput`, ViGEmBus virtual controllers, UDP telemetry parsing, cross-language integration tests.

**Status:** alpha. Built and tested on an emulator and a first real-phone build; real-game testing is next.

---

## 🤹 Belly Bash: a party game you understand in five seconds

> *"I understand this in five seconds, but I want to play ten more rounds."*

A 3D physics party brawler. Four ridiculous big-bellied characters charge across a floating arena
and smash belly-first into each other until someone gets launched off the edge.

- **One button:** tap for a quick bump, hold to charge, release for a Belly Dash, or overcharge into an uncontrolled Super Dash.
- **60-second rounds**, 2–4 local players, bots fill empty slots, instant rematch.
- **Built with design discipline:** a full game design document with ten design pillars, a style guide and a technical architecture doc.
- **Shipped builds:** Android APKs up to v2.2, a Windows PC build and an online server.

**Stack:** Unity 6, URP, C#, PhysX, Unity Input System, TextMeshPro, bot AI.

---

## 💼 CareerPilot AI: a job search that never lies for you

A personal AI career and job-search operating system. You build an **evidence-backed** profile;
CareerPilot finds and ranks jobs, drafts grounded applications with an independent AI reviewer,
tracks outcomes and shows where your skills fall short.

- The AI **never invents** employment, titles, metrics, skills or dates, and weak evidence is labelled as weak.
- Nothing is submitted automatically; a person accepts every proposal.
- Third-party content (job posts, emails, repos) is treated as data, never as instructions.

**Phase 1 complete:** auth, Postgres schema with row-level security, dashboard, profile and
evidence graph, documents, background jobs, CV extraction, privacy controls, CI/CD.
**Next:** GitHub analysis, job ranking, an Application Studio, Gmail tracking and skill-gap plans.

**Stack:** Next.js 15, Tailwind v4, Supabase (Postgres, RLS, pgmq), Node/TS worker on Cloud Run, Claude API with trust-layered prompts, Turborepo, Vitest.

---

## 🎸 GeoShread: a guitar in your browser

An isomorphic, multitouch MPE instrument with a **physical-modelling guitar engine**, running in
the browser with no dependencies. A clean-room build from public design notes and Stanford CCRMA
digital waveguide research.

- Every finger has strike velocity, sideways pitch (slides, bends, vibrato), timbre and pressure.
- Real guitar behaviour: hammer-ons, pull-offs, one voice per string, chords across strings.
- Pitch rounding with a live in-tune indicator, velocity curves and personal calibration.
- Two-polarisation waveguide strings for a realistic shimmer and decay.

**Stack:** JavaScript, Web Audio API, AudioWorklet, Node dev server.

---

## 🏦 Bank Network Management System (academic)

A Computer Networks project in Cisco Packet Tracer: a complete, secure bank network built up in
stages, with a step-by-step lab manual.

- Routing: static, RIPv2, single- and multi-area OSPF with MD5, EIGRP branches, BGP to an ISP.
- Security: firewall and ATM ACLs, SSH, port security, PAT and static NAT, PPP/CHAP.
- A link-failure test showing OSPF reconverging.

---

## Skills

| Area | Tools |
|---|---|
| AI & agents | Claude API, MCP servers and gateways, Claude Code hooks, prompt-injection defence |
| Web | Next.js, React, TypeScript, Tailwind, Supabase, Postgres |
| Backend | Python, Node.js, CLIs, daemons, queues |
| Apps | Kotlin / Android, C# / .NET (Windows) |
| Games & audio | Unity 6, Web Audio, DSP |
| Networking | Routing (OSPF, EIGRP, BGP, RIP), NAT, ACLs, Cisco Packet Tracer |
| Shipping | GitHub Actions, Docker, Cloud Run, automated testing |

---

## Let's talk

I'm open to **internships, collaborations, and early users** for any of the projects above.

- 💼 [LinkedIn](https://www.linkedin.com/in/srijai-kubendiran-3bb09134b/)
- 🐙 [GitHub @SRIJAICJ24](https://github.com/SRIJAICJ24)
- ✉️ [srijaikubu.24@gmail.com](mailto:srijaikubu.24@gmail.com)
