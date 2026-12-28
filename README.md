# OpenSearch Maintainer Agent

An AI engineer that participates in [OpenSearch](https://github.com/opensearch-project) repositories the way a human contributor would: it reads issues and PRs, investigates real codebases, opens pull requests, and responds inline to review feedback. It is invoked by maintainers via `@`-mention, runs on the host of a maintainer's choosing, and uses the maintainer's own AI provider account.

This document describes the project at a conceptual level — what the pieces are, how they fit together, and the design choices that shape them. It is not a setup guide.

---

## The idea in one paragraph

Maintaining a popular open-source project means doing the same investigative work over and over: reproducing reported bugs, tracing root causes through unfamiliar code, drafting fixes for low-controversy issues, and answering questions on review threads. Most of that work is mechanical — read the relevant files, run the relevant tools, write a clear summary. We can have an AI engineer do it. But to be useful, the AI engineer has to behave like a regular contributor: it needs a GitHub identity, a real fork, the ability to open PRs and reply inline to review comments, a clear scope of what it will and won't do, and an obvious way for maintainers to invoke it. This project is an opinionated take on what that engineer looks like.

## What it does, by example

A maintainer leaves a comment on an issue:

> `@os-maintainer-bot please reproduce`

Within ~30 seconds the bot reacts with 👀 on the comment to acknowledge it saw the request. Some minutes later it posts a structured comment titled `[Reproduced]` (or `[Not reproduced]`) describing exactly what it did, what it observed, and what that means for the original report.

Or:

> `@os-maintainer-bot please fix`

The bot investigates, writes the fix on a branch in its own fork, runs the project's pre-commit checks, runs the affected tests, commits with a DCO sign-off, and opens a cross-repo pull request linked to the original issue.

Or, on that pull request, on a specific line of the diff:

> `@os-maintainer-bot why are we removing this?`

The bot reacts with 👀 on the maintainer's review comment and replies inline in the same review thread — conversationally, no formal title, no bot-flavored footer — explaining its reasoning. If the maintainer follows up with `@os-maintainer-bot please update it`, the bot pushes a follow-up commit to the same PR branch and confirms with the new commit's SHA.

The defining characteristic is that the bot is a *participant*, not a notification source. It reads thread context, defers to maintainer corrections, and revises its own work when asked.

## The four components

```mermaid
flowchart LR
    M([Maintainer]) -->|"@-mentions, review comments"| GH[("GitHub<br/>OpenSearch repos")]
    GH -->|polls| B["Bridge<br/>polling daemon"]
    B -->|invokes| A["Agent<br/>capabilities package"]
    A -->|"reads/writes"| W["Local repo<br/>workdir"]
    B -->|"pushes branches,<br/>opens PRs,<br/>posts comments and replies"| GH
    BI["Bot identity<br/>GitHub account and fork"] -.->|"authorship and credentials"| B
    H["Hosting environment"]:::env -.->|runs| B
    H -.->|runs| A

    classDef env fill:#eef,stroke:#557
```

These four pieces are intentionally separable. Each one is a small concern with a clear boundary, and each one can be replaced or upgraded independently.

### 1. The bot identity

A real GitHub account dedicated to the bot. It is the public face of every action the system takes — every PR, every comment, every commit. Users on the OpenSearch repos see comments from `@<bot>`, and that account is what they reply to.

The identity owns:

- A **fork** of every repo the bot writes to. The fix branches live there; cross-repo PRs are opened *from* the fork *into* the upstream repo. Maintainers retain full control over what merges.
- A **personal access token** with minimal scope (read public repos, write to its own fork's branches and to issue/PR comments on the maintained repos).
- The **commit identity** — the name and email used as `Author:` and `Signed-off-by:` on every commit the bot makes.

Why a real account rather than a "bot" abstraction? Because every interaction goes through the standard GitHub channels (issues, comments, reviews, PRs), and the standard channels need a real account on the other end. It also gives the bot a single, recognizable handle that maintainers can `@`-mention.

### 2. The agent capabilities package

This is the *knowledge* of the bot — what it knows how to do, broken into composable pieces.

It contains three kinds of content:

- **SOPs** (Standard Operating Procedures), one per command — `rca.sop.md`, `reproduce.sop.md`, `fix.sop.md`, `triage.sop.md`. Each describes the procedure the AI follows when invoked with that command. They are written like a senior engineer's runbook: read the conversation, form a hypothesis, verify, decide, then act.
- **Tenant packs**, one per repository family the bot supports. Each tenant pack tells the AI how *that specific* codebase is laid out: where the modules live, how to start a local server, where the tests are, what the team's conventions are. This is what lets a single bot serve multiple OpenSearch sub-projects without losing fidelity.
- **Skills**, small reusable knowledge units — for example, "how to format a comment for posting on a GitHub issue versus inline in a review thread". Skills are referenced from the SOPs and tenant packs.

The agent package is consumed by an AI tool at runtime (today: Amazon's `kiro-cli`; the design generalizes to any agent runtime that can execute tool calls and read filesystem context). The package itself contains no code; it's all markdown.

### 3. The bridge

The bridge is a small, single-purpose program that mediates between GitHub and the agent. It is the only component that talks to GitHub directly; the agent never makes API calls.

What the bridge does, in plain language:

- Every 30 seconds, it asks GitHub: *"any new comments, reviews, or review-comments on the repos I watch?"*
- For anything new that mentions the bot's `@-handle` and comes from an allowlisted maintainer, it figures out which command was invoked and reacts on the comment so the maintainer knows the request was received.
- It prepares a clean local checkout of the relevant repository at the right starting point. For a fresh investigation, that's the project's default branch. For a revision request on the bot's own PR, it's the existing PR branch.
- It invokes the agent with a prompt that captures the conversation so far, the request, and where to write the response.
- After the agent finishes, the bridge handles the GitHub-side outcome: posts the comment in the right place (top-level on the conversation tab, or threaded inline reply if the trigger was a line-anchored review comment), pushes any new commits to the bot's fork, and opens the PR if one is being created.

Two principles guided the bridge design:

1. **The agent never touches the network.** It reads the local checkout, writes commits and a response file, and exits. The bridge owns all I/O with GitHub. This keeps the trust boundary clean: the agent runs in its own sandbox and the bridge enforces what gets pushed and posted.
2. **The bot acts like a human contributor, end-to-end.** It uses the same surfaces a human does: 👀 reactions, threaded replies, PR commits with proper authorship and DCO sign-off, force-with-lease only when history actually changed. The "feels like a real engineer" experience is mostly delivered by the bridge — the agent provides the substance, the bridge provides the manners.

### 4. The hosting environment

The agent and bridge have to run somewhere. The hosting environment is whatever machine sits between GitHub and the AI provider:

- A maintainer's laptop running 24/7
- A small VM or container the maintainer rents
- A pre-existing server within an organization

The hosting environment is **bring-your-own**. The system is designed so that anyone with a maintainer-allowlisted GitHub account, an AI provider account (e.g., a Claude or Bedrock account), and a Linux-ish machine can run their own bot. That decentralization is intentional. Every operator runs their own bot identity, their own bridge, on their own host, paid by their own budget. There is no central service.

The host needs:

- Outbound network access to GitHub (for the bridge) and to the AI provider's API endpoint (for the agent runtime).
- A working development setup for the projects being maintained, since the agent runs the project's build and tests as part of investigating and fixing.
- Persistent disk for the local repo checkouts and the bridge's state file.

## How a typical interaction flows

```mermaid
sequenceDiagram
    actor M as Maintainer
    participant GH as GitHub
    participant B as Bridge
    participant A as Agent
    participant W as Workdir

    M->>GH: comment "@bot /fix" or "@bot please fix"
    Note over B: poll cycle (~30s)
    B->>GH: new comments?
    GH-->>B: yes, one matching @-mention
    B->>GH: 👀 reaction (acknowledged)
    B->>W: prepare clean checkout
    B->>A: invoke with prompt + conversation + workdir path
    A->>W: read code, run reproduction / tests
    A->>W: write fix and commit (signed)
    A->>W: write response file
    A-->>B: exit
    B->>W: read response and (if applicable) PR body
    B->>GH: push branch to bot's fork
    B->>GH: open cross-repo PR
    B->>GH: post follow-up comment with PR link
```

The same shape is used for every command. What varies is which SOP the agent loads and what it produces — a comment, a reproduction report, an RCA, or a PR.

## The three kinds of work

The agent recognizes three kinds of intent, regardless of whether the maintainer used a slash-command or natural language:

```mermaid
flowchart TD
    Trigger["@bot mention<br/>from maintainer"]
    Trigger --> Decide{What's being asked?}

    Decide -->|"reproduce / RCA / investigate"| Investigate["Read-only investigation<br/>posts a structured report"]
    Decide -->|"please fix it / address feedback"| Fix["Write a code change<br/>commit, push, open or update PR"]
    Decide -->|"why X? / explain / I disagree"| Explain["Conversational reply<br/>no code change"]

    Investigate --> Output1["Comment tagged [Reproduced]<br/>or [RCA]"]
    Fix --> Output2["Cross-repo PR<br/>or revision commit"]
    Explain --> Output3["Inline thread reply or<br/>top-level note"]
```

The split matters because each kind has a different blast radius. Investigation and explanation are zero-risk: the bot reads code and writes prose. A fix is the only path that produces a remote write, and even there the bot writes to its own fork — the maintainer chooses whether to merge. The bot will not push directly to the upstream repo; the only way its work lands is through human review.

## Design principles

A few choices shape the entire system:

**The bot is a participant, not a notification.** Every output the bot produces is in the surface where the maintainer is already working: the issue, the PR, the line of code being reviewed. There is no separate dashboard, no email digest, no Slack channel. If you cannot see the bot's work in the GitHub UI, the bot didn't do it.

**Explicit invocation, allowlisted invokers.** The bot only acts when an allowlisted maintainer `@`-mentions it. It does not auto-triage every issue. It does not act on comments from random outside contributors. The cost of a bot that responds too eagerly is much higher than the cost of one that requires explicit invocation.

**One commit, one author.** Every commit the bot makes is signed off by the bot's identity, and the commit message follows the project's existing conventions (e.g., `[BugFix] <subject> (#issue-number)`). Maintainers can audit every line.

**Single source of truth for behavior.** The agent's SOPs and skills live in one package. The bridge does not duplicate behavior — it embeds the relevant slice of the agent's documentation directly into prompts so the two cannot drift. To change the bot's behavior, edit the markdown.

**Bring-your-own everything.** The bot identity, the AI provider account, and the hosting environment are all the operator's. The system is a recipe, not a service. Every maintainer who runs an instance is also responsible for it.

**Real PRs, real reviews, no shortcuts.** The bot opens cross-repo pull requests like any external contributor. It pushes new commits to address review feedback. It uses force-with-lease (and only force-with-lease) when it rebases. It does not bypass DCO, branch protection, or any other check the project enforces. If a maintainer can require a check on human contributors, that check applies equally to the bot.

## What this enables

The reason the project is designed the way it is becomes clear when you imagine running it:

- A maintainer drowning in low-effort issue triage can `@`-mention the bot to triage them.
- An issue on a part of the codebase the maintainer doesn't know well? The bot reads the code and proposes an RCA the maintainer can verify in a couple of minutes instead of a couple of hours.
- A small bug that takes 30 minutes of context-loading to fix and 30 seconds of typing? The bot does the context-loading; the maintainer reviews 30 seconds of diff.
- A reviewer leaving line-by-line feedback? The bot reads it inline and either pushes a follow-up commit or pushes back with a defensible reason. Same surface, same etiquette as a human contributor.

The goal isn't to replace maintainers. It's to give every maintainer a junior collaborator who shows up on time, reads the conversation, follows the project's conventions, and doesn't take vacations.

## Where to go next

- **Setup guide**: how to register a bot identity, install the agent package, and run the bridge on your own host. *(Coming soon.)*
- **Tenant authoring guide**: how to add a new repository family to the agent's knowledge — overview, RCA guide, reproduce guide. *(Coming soon.)*
- **Bridge architecture deep-dive**: implementation details of the polling daemon, state file, and prompt construction. *(Coming soon.)*
