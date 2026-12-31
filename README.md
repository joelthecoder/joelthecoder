# 👋 Hey, I'm Joel.

I'm a Senior Software Engineer at [Wealthsimple](https://www.wealthsimple.com). I build financial products, untangle production problems, and create tools that make the next piece of work easier. I've spent 15+ years shipping software across fintech, edtech, SaaS, and security.

I've been an IC, a Tech Lead, and an Engineering Manager. I came back to hands-on engineering because that's where I do my best work. I like taking a complicated problem from “what's actually happening here?” through to a working product, a safer rollout, or a customer who can finally move forward.

## 🛠 Work I'm proud of

- **Helping people open and manage their accounts.** At Wealthsimple, I've owned delivery across backend services, web, and mobile for education savings accounts and beneficiary flows, including production rollouts and backfills. I care about the whole path from opening an account to keeping it working after launch.
- **Removing accessibility barriers.** I led accessibility remediation across the Accounts & Clients domain, fixing issues in account opening, identity verification, and account details, and coordinating the reviews needed to get those improvements shipped.
- **Finding the causes behind recurring customer problems.** I've traced account-state mismatches, failed invitations, and stuck onboarding flows across services, background jobs, and data. That work has led to targeted fixes, recovery plans, and checks that make silent failures easier to catch.
- **Making hard-won knowledge useful to other people.** I turn investigations into runbooks, recurring mistakes into automated checks, and pairing sessions into reusable debugging methods. My experience leading teams still shapes how I work: I want the people around me to have an easier time solving the next problem.

## 🤖 How I work with AI

I use Claude Code and Codex to investigate problems, implement changes, and pressure-test my work. I'm a big fan of [Orca](https://github.com/stablyai/orca) for keeping agents, terminals, and isolated worktrees together in one place.

For accessibility remediation, I used parallel agents to tackle independent fixes, verified their findings, and carried the changes through review. The useful part was turning a backlog of barriers into shipped improvements while keeping each change small enough to review properly.

I build reusable workflows around what works: preserving context, checking assumptions, and verifying outcomes. I own what I ship.

## 🔨 Things I'm building

**[Orca Bridge](https://github.com/joelthecoder/orca-bridge)** — A Rust CLI and reusable library for finding and returning to Orca agent sessions. Search conversations from a terminal or launcher, jump back into a session, send prompts, and turn workspace activity into Unix pipelines.

**[Orca Watch](https://github.com/joelthecoder/orca-watch)** — A Swift terminal dashboard and macOS desktop widget for monitoring Orca agents. Powered by Orca Bridge, it organizes sessions by project, surfaces recent activity, and focuses the selected session's terminal.

**[apple-maps-cli](https://github.com/joelthecoder/apple-maps-cli)** — A macOS CLI that uses MapKit to find places, get directions and ETAs, and save or pin places in Apple Maps.

**[apple-weather-cli](https://github.com/joelthecoder/apple-weather-cli)** — A macOS CLI for Apple Weather conditions, forecasts, and alerts, with readable terminal output and JSON for scripts. It requires no API key.

**Engineering automation system (`~/.claude`)** — A persistent engineering operating system for Claude Code and Codex. Workpad carries decisions, investigation evidence, and unfinished work across sessions. Reusable workflows take tasks from diagnosis through implementation, review, and verification, with explicit evidence requirements for completion. Review feedback and recurring failures become reusable checks, so lessons from one task improve the next.

A Go runtime prepares daily context, surfaces follow-ups, checks for stale instructions, and repairs bounded local automation failures. Spending limits, tool permissions, and quiet notifications support background work while keeping consequential decisions visible. The result is an environment where context accumulates, work survives interruptions, and the workflow improves alongside the code.

## 💻 Usually working with

**Languages:** TypeScript · Ruby · Rust · Go · Swift · SQL · Shell

**Frameworks & tools:** React · React Native · Rails · GraphQL · AWS · Docker · Datadog · Sentry

## 🔗 Find me

[LinkedIn](https://www.linkedin.com/in/joellanglois) · [Email](mailto:joelthecoder@gmail.com)
