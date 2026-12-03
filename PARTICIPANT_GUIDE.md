# Code"IT"On – Participant Guide

**Saturday 5 December, 1:00 PM to Sunday 6 December, 1:00 PM · Wells Fargo, Carnation Building, Bangalore**

**Contents:** [1.Code"IT"On at a Glance](#1-the-basics) · [2. Get Ready Before the Event](#2-before-the-event) ·
[3. Set Up Your Laptop & Required Tools](#3-software-to-have) · [4. Need Help?](#4-getting-help) ·
[5. Submission Requirements and Final Checklist](#5-what-to-submit) · [6. Event Schedule & Key Milestones](#6-event-timeline) ·
[7. Frequently asked questions](#7-frequently-asked-questions)

## 1. Code"IT"On at a Glance

- Teams of 5, formed by the organisers. Each team gets one of 10 problem statements.
- Each team works in its own private repository in the `ewfx` GitHub organisation, for example
  `ewfx/codeiton26-uc03-t07`. You choose your team name on the day.
- Your full problem statement will be emailed to you by the recruitment team on **Friday 4 December**. It will also
  be added to your team's repo as `USE_CASE.md`, with a `Data and FAQs` folder of sample data and answers to common
  questions. Run `git pull` to get them.
- The build runs overnight, 4:00 PM Saturday to 6:00 AM Sunday. At 6:00 AM every repo becomes read-only. Only what
  is on `main` at that moment is evaluated.
- You can't switch problem statements or teams.

## 2. Get Ready Before the Event

- **GitHub account.** Use your own personal account, the one you gave us. A typo in the username means no access.
- **Accept the invite.** An email from GitHub invites you to the `ewfx` organisation. It goes to the email on your
  GitHub account, not your work email, so check spam. You can also accept it at
  [github.com/orgs/ewfx/invitation](https://github.com/orgs/ewfx/invitation) while signed in. Invites expire after
  7 days.
- **Check access.** Once you're added to the respective team repos on 4th Dec, clone your team repo, add a file called `ACCESS_CHECK.md` with your name in
  it, and push it, to confirm your access works. If you see "404" or "403", raise an issue in the help repo
  ([section 4](#4-getting-help)) straight away, not on the night.
- **Install your tools** ([section 3](#3-software-to-have)) and make sure they run.
- **Read** `USE_CASE.md`, the `Data and FAQs` folder and the repo `README.md` on Friday 4 December.

## 3. Set Up Your Laptop & Required Tools

You'll be working on your own laptop during Code"IT"On. All the tools below are free to use. Please install and
check everything before the event, so you can spend your hackathon time building, not setting up.
Please ensure to carry your laptop and the charger!

### Required Tools

| What | Details |
|---|---|
| VS Code | Primary IDE. All recommended AI coding agents are VS Code extensions. Check: `code --version` |
| Python 3.12+ | Fastest path from idea to working proof of concept. Required for FastAPI, pytest and most AI libraries. Check: `python3 --version` |
| Node.js 22 LTS | Required for React, Next.js, Tailwind CSS and Playwright. Check: `node --version && npm --version` |
| Git | Required for collaboration and submission. Check: `git --version` |
| Docker Desktop (or Rancher Desktop / Podman Desktop) | We build and run your app from your `Dockerfile`, or with `docker compose` if it has several services, so test it locally. Docker Desktop is free for personal use; Rancher Desktop and Podman Desktop are free alternatives. Check: `docker --version && docker compose version` |
| SQLite | Zero-config database, built into Python: no separate install. Check: `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"` |
| Chrome | For demos, debugging with DevTools, and Playwright end-to-end testing |
| AI coding agent | Install one of the free, open-source VS Code extensions: **Continue.dev** or **Cline**. Confirm it's active and connected to a model before the event |
| Screen recording | For the demo video |

### Optional Tools

| What | When you need it |
|---|---|
| Ollama + a local model | Run AI models locally with no API costs: `ollama pull qwen3-coder`. Minimum laptop: 16 GB RAM, 100 GB free disk |
| Java 21 (Temurin) | If your team chooses Java + Spring Boot instead of Python + FastAPI |
| Go 1.22+ | If your team needs a high-performance backend or event indexer |
| Rust + Cargo | If your team prefers Rust for backend services or systems-level components |
| Foundry (forge, anvil, cast) | If your team picks a blockchain challenge: EVM Solidity development toolkit |
| IntelliJ IDEA Community | Alternative IDE, especially strong for Java/Spring Boot |
| Diagrams | draw.io (diagrams.net) or Excalidraw, for the architecture diagram |

**Using Rust or Solidity?** We run your tests automatically for Python, Node.js, Java (Maven or Gradle) and Go. For
anything else, add a `Makefile` in the repo root with a `test:` target that runs your tests, or they won't be run.

### Recommended technology stack

VS Code + Continue/Cline + Python/FastAPI + React + SQLite + Docker + Playwright. This gives every team a completely
free set-up to design, build, test and demo a full-stack application overnight.

Bring your laptop and charger.

### AI coding assistants

Free, open-source tools recommended: **Continue.dev** and **Cline** (VS Code extensions). Also permitted: GitHub
Copilot Free, Cursor, Claude Code, OpenHands or similar. Your team owns everything it submits: every member should be
able to explain the code and the design to the jury. Never paste secrets, keys or personal data into an AI tool.

If your solution itself calls an LLM, bring your own API key or use Ollama for free local inference. Keep keys in
`.env`, never in the repo, and mock LLM calls in your tests.

## 4. Need Help? Here’s Where to Go. 

Technical problems with GitHub (invites, repo access, pushing, the self-check) go to the help repository:
[github.com/ewfx/help](https://github.com/ewfx/help) → **Issues** → **New issue**. One issue per problem.

- Include your team (for example `t07`), your GitHub username, what you were doing and the exact error message or a
  screenshot.
- Never paste passwords, tokens or API keys into an issue. Issues are visible to all participants.
- Check the existing issues first; your question may already be answered.
- On the night we aim to respond within 15 minutes.

| Who to ask | For |
|---|---|
| Help repo | GitHub access and repository problems: invites, "404" or "403", pushing, the self-check |
| Your mentor (shared on the day of the event) | Approach, scope, architecture, how a bank would look at your solution. Mentors guide; they don't write code |
| Problem statement owner (shared on the day of the event) | What the problem statement means, what's in or out of scope, the business context. Ask through your mentor |
| Recruitment team | Travel, food, attendance, team changes and anything else administrative |

## 5. Submission Requirements and Final Checklist

Your repo is your submission. Everything must be on `main` before 6:00 AM.

| Item | What we expect |
|---|---|
| `README.md` | Your own, with every section of the template filled in: problem, solution, architecture, how to run, tech stack, security, team roles |
| Code and tests | Source under `code/src`, tests under `code/test`. Tests must pass without internet access, so mock external calls |
| `Dockerfile` | Replace the placeholder with your own. It must build from a fresh clone (commit every file it copies), include your test tool, and start your app listening on `0.0.0.0`. Several services? Add a `docker-compose.yml` as well |
| Architecture diagram | An image (PNG or SVG) in `artifacts/arch/` |
| Demo video | A link (YouTube or Loom, 3–5 minutes) in `artifacts/demo/DEMO.md`. A link that isn't in the repo at 6:00 AM doesn't count |
| Presentation deck | Use the presentation template in the `docs/` folder of your repo. Fill in every section for the finalist presentation |
| `.env.example` | Names of every environment variable your app needs, with no real values |
| `submission.yaml` | Leave it exactly as we filled it in |
| `Data and FAQs/` | The data we provided. Leave it in this folder; put your own code under `code/` |

- **Self-check:** in your repo, **Actions → Submission self-check → Run workflow**. It builds, tests and starts your
  app the way we will, and tells you what's missing. Run it after big changes and once more around 4:00 AM.
- **Never commit** secrets, API keys or real personal or customer data. Use synthetic data only.
- Delete the "Delete this file" placeholder READMEs and the template's checklist sections.

## 6. Event Schedule & Key Milestones

| Day | Time | Activity | What you do |
|---|---|---|---|
| Day 1 | 2:00 PM – 2:30 PM | Move to problem rooms | Join your problem statement's room and set up your team's workspace |
| Day 1 | 2:30 PM – 3:30 PM | Problem deep dive | Clarify the expected outcomes, constraints, technical resources and acceptance criteria |
| Day 1 | 4:00 PM – 9:00 PM | Build and technical mentoring | Start building, integrate components, use the mentor check-ins |
| Day 1 – Day 2 | 9:00 PM – 6:00 AM | Overnight build | Finish integration, testing, packaging and demo preparation |
| Day 2 | 6:00 AM | Submission and code freeze | Repos lock; your submission is what's on `main` |
| Day 2 | Morning | Finalists | Finalists are announced |

## 7. Frequently asked questions

**Can we use open-source libraries and public APIs?**
Yes. Follow their licences, list every dependency in your README, and make sure your solution runs without paid
services or licences.

**Can we work on branches?**
Yes, but only `main` is evaluated. Merge and push well before 6:00 AM.

**We pushed one minute after 6:00 AM.**
It won't count. The freeze applies to every team the same way, so push early and often.

**Can we use real Wells Fargo data or systems?**
No. Use the sample data in your repo's `Data and FAQs` folder, or generate your own synthetic data.
