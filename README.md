# The Machine

97 scheduled jobs and roughly 80 agents run on one Mac Studio. They
handle my inbox, calendar, meetings, research, health, relationships and
a software venture. The high-volume model work (embeddings,
transcription, email classification, the nightly memory synthesis) runs
on models hosted on the machine itself. Work goes to paid cloud models
where a wrong answer costs something. This repo is the map: what runs, how the pieces talk to
each other, and why each piece sits where it does.

I have worked on AI products for close to a decade: an AI bidding engine
at Acquisio in 2016, a portfolio of 12 AI startups at Creative
Destruction Lab alongside Mila in 2017, two ML models shipped to
production at Officevibe in 2019, and the MLOps process behind a second
production team at Workhuman in 2021. What changed in 2025 is that I
started building the systems myself instead of directing the people who
build them. This is what that produced.

The configs and data stay private for obvious reasons. The architecture,
the design decisions and the failure stories are all here. Several
platforms underneath are other people's open-source projects. I chose
them, wired them together, run them and extend them, and I wrote the
pipelines, routing policy and reliability layer around them.
[Who built what](#who-built-what) at the bottom draws that line exactly.

## New to this? Read this first

You do not need an AI background to follow the rest. These are the terms
that come up, in plain English.

| Term | What it is | Why it matters here |
|---|---|---|
| **Agent** | An AI model given a job, tools and written instructions. It runs on a schedule or when a message arrives. | Agents do the work. Everything else in this repo exists to feed them, route to them or keep them alive. |
| **Local model** | An open-weight model running on my own hardware instead of a vendor's servers. | Each call costs nothing, and the data never leaves the machine. Local models are weaker at judgment, so routing matters. |
| **Cloud model** | A frontier model like Claude, paid per use. | Much better at judgment. Used where a mistake is expensive. |
| **Routing** | Deciding which agent gets a piece of work, and which model that agent uses. | This decides both the cost and the quality of every answer. |
| **Embeddings** | Text turned into numbers so search can match meaning, not just the same words. | It lets an agent find "the pricing call with the clinic" without knowing the exact title. |
| **MCP** | Model Context Protocol, a standard way to plug a tool or a data source into any AI app. | One memory server serves Claude Code, Codex, Claude Desktop and my chat agents alike. |
| **OpenClaw** | An open-source agent gateway. It connects chat apps to agents and runs agents on schedules. | It is why my phone is the interface to all of this. Each Telegram group is wired to one agent. |
| **Paperclip** | An open-source platform for running "companies" of agents with roles, an org chart, an issue tracker and hand-offs. | It is how one person runs a 39-agent product organization. |
| **Claude Code, Codex** | Coding agents that run in the terminal, from Anthropic and OpenAI. | I use both. They share one memory, so either can pick up the other's work. |
| **gbrain** | An open-source personal knowledge graph ([garrytan/gbrain](https://github.com/garrytan/gbrain)). Every person, company, meeting, email and project becomes a linked, searchable page. | Agents look things up before they answer instead of guessing. More in [system 1](#1-memory-spine-gbrain-and-mnemo-cortex). |
| **Mnemo Cortex** | An open-source memory layer for AI agents ([GuyMannDude/mnemo-cortex](https://github.com/GuyMannDude/mnemo-cortex)). It records what each session did, decided and ruled out. | AI tools forget everything when a session ends. Mnemo is how they don't. |
| **MLX, oMLX** | MLX is Apple's machine-learning framework for its own chips. oMLX serves MLX models over the same API that OpenAI and Anthropic use. | Any tool built for a cloud model can use a local one by changing one URL. |
| **Ollama** | A popular local model runner. | Here it does one job well: embeddings. |
| **launchd** | The macOS built-in service manager and scheduler. | It keeps services running, restarts them when they die and fires scheduled jobs. |

## The whole thing on one page

```mermaid
flowchart TD
    subgraph IN[How I talk to it]
        TG[Telegram<br/>one group per domain]
        VB[iPhone Action Button<br/>voice notes]
        TALK[Talk mode<br/>on-device speech loop]
        CLI[Claude Code + Codex<br/>terminal]
    end

    subgraph ROUTE[Routing]
        GW[OpenClaw gateway<br/>chat group to agent]
        POL[Model policy<br/>local or cloud, by cost of a mistake]
    end

    subgraph AGENTS[Agents]
        OC[9 OpenClaw agents<br/>operator, coach, council, property, voice, coding]
        PC[Paperclip<br/>5 active companies, 69 agents]
        EA[Scheduled Claude tasks<br/>EA briefs, weekly signal diff]
    end

    subgraph MODELS[Models]
        LOC[Local on the Mac Studio<br/>oMLX, Ollama, speech server]
        CLOUD[Cloud<br/>Claude Sonnet and Opus, OpenRouter]
    end

    subgraph MEM[Memory]
        GB[gbrain<br/>17.7k linked pages]
        MN[Mnemo Cortex<br/>every session, plus a nightly dream]
        OBS[Obsidian vault]
    end

    subgraph PIPE[Pipelines]
        GM[Gmail + 6 calendars into gbrain]
        MT[Meetings: record, transcribe, act]
        VP[Voice: transcribe, classify, file]
        BR[Briefings to Telegram, email, audio]
    end

    subgraph REL[Reliability]
        WD[Watchdogs<br/>auto-restart]
        HC[Health checks<br/>alert on change]
    end

    TG --> GW --> OC
    TALK --> OC
    VB --> VP --> OBS
    OC --> POL
    PC --> POL
    EA --> POL
    CLI --> POL
    POL --> LOC
    POL --> CLOUD
    AGENTS <--> MEM
    CLI <--> MEM
    PIPE --> GB
    REL -.watches.-> AGENTS
    REL -.watches.-> PIPE
```

## A day on the machine

The diagram shows how the pieces fit. This list shows what they do. It
is a normal weekday, in order, with no human starting anything.

| When | What happens |
|---|---|
| Every 15 seconds | Claude Code and Codex conversations are captured into shared memory. Either tool can pick up where the other stopped. |
| Hourly | Gmail and six calendars sync into gbrain. A catch-up job embeds anything new on a local model. |
| 03:00 | Mnemo "dreams": a local model reads every agent's activity from the previous day and writes one synthesis. Each agent starts the day briefed on what the others did. |
| 04:00 | Platform health runs 9 diagnostic modules and sends a numbered digest to Telegram. Each item has a one-command fix. |
| 05:00 | The executive-assistant brief: today's calendar, inbox triage with replies drafted (never sent), and decisions waiting on me. Delivered to Telegram and a Notion page. |
| 06:45 | Planned tasks sync onto the calendar. |
| 07:00 | Daily briefing lands in Telegram. |
| 08:05 | Fitness readiness check-in. Training for the day adjusts to the answer. |
| 09:00, 13:00, 20:00 | Accountability check-ins on Telegram. If I go quiet, the agent escalates through other channels. |
| Before each meeting | A prep card: everything gbrain knows about the people and company, plus fresh external research gated by how stale the existing notes are. |
| After each meeting | The recording is transcribed, filed as a gbrain meeting page, and the action items are pulled out with owners and dates. |
| Any time | One press of the Action Button records a voice note. It is transcribed on-device, classified into one of 8 categories and filed in the vault within seconds. |
| 16:00 | Inbox wrap: a second triage pass, a check on open drafts, a preview of tomorrow and a list of open loops. |
| 21:00 | Evening reflection. Scores feed the planning system. |
| Every 15 minutes, all day | gbrain sync health runs 9 checks and alerts only when the set of problems changes. |

Weekly and monthly runs sit on top of that. Monday brings a six-week
calendar audit (unconfirmed meetings, travel gaps, load), a competitor
scan and a weekly signal diff on structural AI-industry shifts that ends
as a podcast-style audio overview. Sunday brings the weekly reviews, a
fitness plan and a meal plan with a priced shopping list. The relationship
council runs twice a week. The first of each month brings a monthly
review.

## Start here

**[The Machine](the-machine.md)** is the long-form tour: seven chapters
covering the whole system, what it taught me and what broke. It was
written in August, so its counts are older than the ones below. Read it
if you want the story rather than the map.

## Case studies

- [The Assessment That Became an Operating System](case-studies/01-assessment-driven-agents.md):
  how a psychometric profile became the design constraints for an agent fleet
- [Every Agent Wakes Up Knowing What the Others Did](case-studies/02-memory-spine.md):
  building cross-agent memory, and everything that broke on the way
- [One Sentence In, One Company Out](case-studies/03-psychbill-idea-to-company.md):
  how one logged sentence became a billing venture, through the overnight
  queue, a PRD, a revenue model and an agent company
- [Cheap Models, Expensive Mistakes](case-studies/05-local-model-routing.md):
  benchmarking local models against frontier ones, a 20-trial reliability
  harness, and where the local-to-cloud line belongs
- [I Built the Product Org I Used to Hire](case-studies/06-product-compass.md):
  an agent product organization with a CPO agent, and what it revealed
  about which parts of product management can be written down

## Demos

[demos/](demos/) has a terminal capture of one of these systems running.
It renders from a script, so the GIF regenerates against the current
state of the machine instead of aging into a claim I can no longer
reproduce.

## The systems

### 1. Memory spine: gbrain and Mnemo Cortex

An AI agent normally starts every session knowing nothing about you. The
memory spine fixes that with two layers. They answer different
questions, which is why there are two.

**gbrain holds what is known.** It is a knowledge graph: one page per
person, company, meeting, email, project, concept and goal, linked to
each other, with a dated timeline on each page. Every page is split into
chunks and embedded so it can be searched by meaning. Gmail and six
calendars feed it automatically. Today it holds 17,723 pages, 48,734
searchable chunks, 5,666 links and 14,452 timeline entries. It runs as an
MCP server, so every agent and both coding tools query the same graph. It
is also served over Tailscale, behind an authentication guard, so AI
clients off the machine can use it too.

Why that matters: ask an agent about a person and it reads that person's
page, the meetings they were in and the emails you exchanged before it
writes a word. A model with good recall of your world beats a smarter
model that has to guess.

**Mnemo Cortex holds what was done.** It records what each AI session
did, decided and ruled out, searchable by meaning. Ruled-out approaches
turn out to be the most valuable thing it stores, because they stop the
next session from trying the same dead end. Four agent hosts write to it:
Claude Code, Codex, Claude Desktop and the OpenClaw fleet. It also holds
more than 5,800 notes of my own thinking, imported from an earlier
system, so an agent can check what I have said about a topic before
answering for me.

Every night Mnemo runs a "dream" on a local model. It reads the day's
activity across every agent and writes one synthesis that each agent
loads the next morning. Conversations from Claude Code and Codex are
captured every 15 seconds. A handoff between the two tools points at an
exact receipt, and the receiving tool has to read and acknowledge it
before acting.

Claude Code hooks wire it together. Session start pulls relevant context.
Before any web search, a hook checks both memory layers first. Session
end saves a summary.

What broke, because this is the part that teaches: one gbrain upgrade
started deferring embeddings on large syncs, and nothing ran the
catch-up. Overnight the index went from 100% embedded to 4%. Search kept
answering, ranked over only the newest pages, so answers quietly skewed
toward whatever had been touched that day. Nothing errored. I found it
because an agent answering "who is this person" missed the person's own
page. An hourly catch-up job and a health check now cover it. I also
diagnosed and patched an upstream sync bug where an encrypted repository
reached the database as ciphertext, and reported it upstream.

### 2. Local model hosting

Three local servers run on the Mac Studio next to the cloud models.

| Server | Models | What they do |
|---|---|---|
| **oMLX** (Apple MLX) | Qwen3.6 35B-A3B (a mixture-of-experts model that activates 3B parameters per token), gpt-oss-20b, Qwen3-4B Instruct, Parakeet | Memory reasoning, email classification and digest writing, the voice and coding router agents, the nightly dream, speech recognition |
| **Ollama** | nomic-embed-text, qwen2.5-coder 3B | Every embedding in the system: 48k gbrain chunks, Mnemo and the agents' own memory search. The coder model is the default for OpenCode. |
| **Speech server** | On-device ASR, TTS, voice activity detection, diarization | Talk mode, where speech-to-text and text-to-speech run locally around a local 4B model |

Two more local paths sit around them. A transcription script pairs
Parakeet with pyannote to produce speaker-labelled transcripts
(`[mm:ss] SPEAKER: text`) entirely on-device. `cc-local` runs the real
Claude Code harness against the local oMLX server through its
Anthropic-compatible endpoint, so a coding agent can work in a repo
without a cloud call.

Running models locally is free at the margin. Keeping them running is not
free. Three failures shaped how this layer works now:

- **The one-resident-model trap.** oMLX keeps one model loaded and
  refuses to swap it out. A request for any other model returns HTTP 507.
  Callers that treated that as "no answer" failed silently for seven days
  before anyone noticed missing reports. The email pipeline now raises a
  loud, specific error on 507 and uses the model that is kept resident.
  That is mitigated, not solved: if another agent holds a different model
  when a job fires, the job still fails. It just fails where I can see it.
- **The vanished model.** A model was removed from Ollama, so the monthly
  email digest got a 404 on every run for three months. It fell back to a
  plain index email that looked enough like a digest that nobody noticed.
  The fallback worked, which is exactly why nothing alerted.
- **The context window that lied.** The embedding model's config
  advertises 8,192 tokens. Its real ceiling is 2,048. Chunks sized for the
  advertised number never embedded and failed again on every hourly
  sweep. Testing found that 1,228 and 1,000 still failed on link-heavy
  email. Only a 600-token cap cleared all of them.

The August benchmark still frames the trade-off. On the same Qwen3-8B
model, the MLX server I used then decoded about 1.5x faster than Ollama,
but it was single-threaded and dropped roughly one connection in four
under load. Ollama was slower and made zero errors across 80-plus calls.
Generation has since moved to oMLX anyway, with the one-resident-model
limit handled as above. Embeddings stayed on Ollama, where concurrent
requests queue cleanly. The full method is in
[Cheap Models, Expensive Mistakes](case-studies/05-local-model-routing.md).

Public code: [qwen3-tts](https://github.com/JustinTSmith/qwen3-tts) and
[voice-finetune](https://github.com/JustinTSmith/voice-finetune).

### 3. Routing

Routing happens at three levels: which agent gets the work, which model
that agent uses, and what happens when the model fails.

**Which agent.** The OpenClaw gateway binds each Telegram group to one
agent. The daily-brief group, the coding group, the accountability group,
the relationship council and the property group each reach their own
agent with its own instructions, memory and model. Scheduled jobs address
agents directly by ID. One phone covers every domain without any domain
leaking context into another.

**Which model.** Work is routed by what it costs to get it wrong, not by
which app it came from:

| Work | Runs on | Why |
|---|---|---|
| Embeddings, speech-to-text, diarization, text-to-speech | Local | Mechanical, high volume, private |
| Email classification and digest writing | Local (gpt-oss-20b) | Thousands of calls with low stakes per call |
| Nightly cross-agent dream, memory reasoning | Local (Qwen) | Runs every night, and $0 means it never gets cut |
| Voice and coding router agents | Local (Qwen3-4B) | They dispatch work and do not answer |
| Weekly briefing | Split: local model reads the whole newsletter pile, Claude Opus writes from the distilled analysis | The expensive model never reads the raw pile, which is where the cost would go |
| Day-to-day agents: operator, accountability, property | Claude Sonnet, with a fallback model | Judgment, tone, real consequences |
| Relationship council | Claude Opus | The highest-judgment work in the fleet |
| Paperclip companies | Claude for the product org and most of the medical council. The equity desk and the venture teams are set up for local models through OpenCode. | Role by role: judgment-heavy roles get the frontier model |

**When it fails.** Every chain has somewhere to fall back to. The voice
pipeline tries a paid cloud model, then a free one, then a local one.
Mnemo's reasoning runs behind a circuit breaker that fails over to a
second provider and retries the primary later. Day-to-day agents carry a
fallback model in config.

**The small-router pattern.** The coding agent runs on a 4B local model
and is forbidden from answering questions about code. Its only job is to
turn a message into a call to `cc-local`, which runs Claude Code in the
right repo. The list of allowed repos lives in the script, not in the
model's judgment, because the model once guessed a path and got it wrong.
A small cheap model is a good dispatcher and a poor authority, so it is
only ever used as a dispatcher.

A classifier-based router is on the shelf as a prototype. It runs two
model passes per message: one picks the mode the message needs (operator,
coach, strategist), the other picks what should happen to the work
(eliminate, automate, delegate, optimize). The pair then maps to an agent
and a model. It is not wired into the live path. The design is worth
keeping, and I mean to revive it.

### 4. Executive assistant

Three scheduled Claude tasks act as an executive assistant. They run
under one written playbook covering guardrails, VIP senders, calendar
rules and protected time blocks. The morning brief covers the calendar,
inbox triage and pending decisions. The afternoon wrap does a second inbox
pass and previews tomorrow. The Monday audit looks six weeks ahead for
unconfirmed meetings, travel gaps and overloaded days. All three deliver
to Telegram and a Notion page, and I can reply in the thread to act on any
item. The assistant drafts replies and never sends them. That rule is in
the playbook, and the send and delete tools are also blocked in config,
so the rule does not depend on the model choosing to follow it.

### 5. Meeting intelligence

Fathom records calls across Zoom and Google Meet. After a call, a capture
job pulls the transcript into a gbrain meeting page linked to everyone
who attended, and pulls out action items with owners and dates. Before a
call, a prep job builds a card from what gbrain already knows. It adds
external research only when the existing notes are stale: company news
and the person's recent public posts. There is no manual review step by
design. The meeting page is the review.

### 6. Voice pipeline

One press of the iPhone Action Button. Audio lands in iCloud, a watcher
transcribes it on-device, a model classifies it into one of 8 categories,
and it files itself into the right vault folder. Seconds, no manual
filing. Three redundant triggers make sure a note never sits unprocessed.

### 7. Briefings and research to audio

The same intelligence goes wherever I will actually take it in: a
Telegram brief every morning, and a Monday signal diff on structural shifts
in AI written to gbrain, Notion and email. The weekly briefing chain runs
seven steps unattended. It loads the signal diff, fetches the newsletter
stack from Gmail, analyzes it locally, writes it with a frontier model,
saves it, drafts the email, and finally builds a podcast-style audio
overview in NotebookLM against a written editorial brief.

The audio step changed my behavior. A briefing I have to sit down and
read competes with everything else I have to sit down and read. A
fifteen-minute audio overview plays while I drive or train. The audio
step runs in the background, so a failure there never blocks the written
briefing. Public output:
[weekly-briefings](https://github.com/JustinTSmith/weekly-briefings).

### 8. Relationships

Gmail and Calendar feed a 6-phase relationship pipeline: fetch, hard
filters, AI classification, scoring, and a learning loop that remembers
every correction. On top of it, a relationship council agent on Claude
Opus prepares three no-ask reach-outs a week, plans small dinners for my
network, preps birthdays on Sundays, and runs a regular review of the
handful of people I spend the most time with. Public code:
[personal-crm](https://github.com/JustinTSmith/personal-crm).

### 9. Coaching systems

Four systems use the same machinery to keep me honest.

- **Accountability agent.** An MCP server I wrote that runs three
  check-ins a day plus evening and weekly reviews. It escalates when I go
  quiet and it adapts to patterns instead of punishing them. It is
  absorbing the older planning system, whose scoring engine is public at
  [Life-Operating-System](https://github.com/JustinTSmith/Life-Operating-System).
  The planner works from a weighted value hierarchy and energy-gated
  operating modes (RECOVERY, BUILD, SPRINT). The scoring is deterministic
  Python. The model handles the conversation.
- **Goal engine.** An interactive skill walks a goal through Kegan and
  Lahey's Immunity to Change analysis: vision, anti-vision, identity
  requirements and the hidden competing commitments that kill goals from
  below. The finished goal lands in the vault, where the weekly planner
  breaks it down and the accountability agent supervises it. By the time a
  goal is written down here, it has a supervision chain attached.
- **Fitness coach.** A four-agent team: a coach, a nutritionist, an
  adversary that argues with the plan, and an intake agent. They work from
  two wikis, general training doctrine and a source-of-truth file about
  my own body. They run a daily readiness check that adjusts the day's
  training. They also build a weekly meal plan that hits macro and fibre
  targets and lands on the calendar as timed meals. The shopping list goes
  to Reminders, tagged by store, with a cost estimate from two local
  grocers.
- **Medical council.** See system 10.

### 10. Agent companies

Five active companies run on Paperclip, staffed by 69 agents who hold
roles, work issues and hand off to each other. 49 run in Claude Code and
20 are set up for local models through OpenCode. I also wrote an
OpenRouter adapter for Paperclip that gives agents a real multi-turn
tool-calling loop, API tools and approval gating.

Every agent's instructions answer four questions and nothing else: where
work comes from, what it produces, who it hands off to, and what triggers
it. That contract is what makes a set of agents an organization rather
than a group chat.

**Product Compass (39 agents today; the case study describes it at 48).** A full product and go-to-market org
chart. A Chief Product Officer agent handles intake, routing and
synthesis, delegating to VPs and Directors across Discovery, Strategy,
Execution, Market Research, Data Analytics, Go-to-Market and Marketing.
Under them sit specialists: PRD Writer, Pricing Strategist, Competitive
Intelligence Analyst, OKR Specialist, Experiment Designer, SQL Analyst
and more. It once ran a 29-issue product program end to end: discovery,
segmentation, sizing, two gated phases, roadmap, OKRs, an MVP PRD and a
sprint plan. The next day that became committed code, a React and Vite
MVP deployed on Vercel. Full story in
[I Built the Product Org I Used to Hire](case-studies/06-product-compass.md).

**Medical council (12 agents).** Twenty years of chronic fatigue with no
diagnosis is a research problem disguised as a medical one. Specialist
agents (sleep medicine, hematology, gastroenterology, ENT, ophthalmology,
a psychiatrist and a bench of researchers) work the same evidence from
their own disciplines and argue. A lead forces a written consensus with dissent
recorded rather than smoothed away. The output is a structured
differential with mechanisms, probabilities and a ranked test list,
written to hand to an actual physician. It produces better-prepared
questions, not answers, and every report says so.

**Equity research desk (8 agents).** Analysts work the same securities
from deliberately incompatible philosophies: value, technical,
fundamentals, sentiment and growth, with a risk manager on top. They
score conviction independently, and a synthesis agent builds a matrix
showing where they agree and where they split. I read the splits first.
It has been idle since June.

**Venture teams.** Two role-based teams (CEO, CTO, CMO, engineer, product
owner, UX researcher). The billing venture's team has worked more than 700
issues. The design bet in its
core product: the model reads the clinical note and extracts facts with
evidence. A plain-code rules engine, unit-tested line by line against the
official fee schedule, turns those facts into claim lines. Models are good
at reading messy notes and bad at being reliably exact, so each half does
what it is good at. Anything ambiguous goes to a human. An eval compares
this design against two model-only versions.

### 11. Skill compiler

A converter skill
([book-to-skill](https://github.com/JustinTSmith/ai-operator-skills))
ingests a document (PDF, EPUB, DOCX and more) and pulls out structure
instead of a summary: named frameworks, actionable principles,
techniques, anti-patterns and the author's voice. It layers them into a
skill an agent loads on demand. One book-derived skill now triggers
whenever I review goals or weekly plans and checks every item against
that book's framework. Reading the book once left behind something that
keeps running.

### 12. Self-healing layer

Anything that runs unattended will eventually die without telling anyone.
This layer exists so I hear about a breakage from an alert instead of
from three weeks of silence.

- **Watchdogs.** Separate watchdogs cover the core AI services, the memory
  server, the agent gateway (checked every minute), the email pipeline,
  the fitness prompts and meeting prep. Each notices when its piece stops,
  then restarts it through launchd or raises an alert.
- **Platform health.** Every night, 9 check modules run concurrently:
  backups, configs, cron coverage, gateway, git, logs, skills and more.
  The digest reaches Telegram as a numbered list. `--drill N` shows full
  detail, `--heal N` runs the fix, and `--heal all` runs every fix. The
  numbering is the whole interface. A monitoring system that hands me a
  wall of text is one I stop reading by week three. An uncurated run is in
  [demos/02-platform-health](demos/02-platform-health/).
- **Sync health.** Every 15 minutes, 9 checks cover the knowledge
  pipeline: dead sync jobs, the index lagging git, a missing daily page,
  a stale Gmail watermark, a stale autopilot heartbeat, the remote-access
  guard, nightly database backups and the encrypted offsite copy. It
  alerts when the set of problems changes, repeats every 24 hours while a
  problem persists, and confirms recovery. I built it after finding that
  the daily briefing had not reached gbrain for a month and Gmail ingest
  had been failing on a revoked token for a week. Throughout, the status
  command reported every source healthy.

## The pattern worth stealing

Three of these systems run the same architecture pointed at different
problems: the medical council, the equity desk and the fitness coach's
adversary. Give several agents genuinely incompatible priors. Make them
work the same evidence independently. Then force a written synthesis that
records dissent instead of averaging it away.

One agent asked to "consider multiple perspectives" produces a bland
consensus, because it is one prior wearing costumes. Agents with real
disciplinary commitments actually disagree, and the disagreement is the
signal. It is the most portable thing I have learned building any of
this, and I use it outside the fleet on product decisions and technical
review.

## What I learned building this

- **Silent failure is the default.** Every serious incident here produced
  no error at all: a 507 read as "no answer", a 404 that degraded into a
  plausible fallback, an index that answered from 4% of itself, a feed
  that stopped while its status stayed green. A completed job is not
  evidence that content arrived. Health checks should test the outcome,
  not the process.
- **Memory changes agent behavior more than model choice does.** A
  mid-tier model that remembers last week beats a frontier model with
  amnesia for most daily work.
- **Route by the cost of being wrong.** Mechanical work goes local,
  judgment goes to the cloud, and some jobs split across both.
- **Put guardrails in code, not in the model's judgment.** The repo
  allowlist lives in a shell script. Guest-facing messages from the
  property agent never send without my explicit approval, whichever model
  is running. The assistant drafts and never sends.
- **Local models need operations, not just downloads.** One-resident-model
  limits, context windows that differ from the spec, and models that
  disappear from a registry are all real. They are cheap to handle once
  you know about them and expensive until you do.
- **Clocks are infrastructure.** macOS and Node disagreed about British
  Columbia's move to permanent UTC-7, so a set of scheduled jobs fired an
  hour late. A job that runs "just after" another job has to allow for
  that gap, or poll.

## Numbers

Counted 2026-11-30. Each number is what the stated command printed on
that date. They drift, so they carry a date.

- **97 scheduled jobs:** 51 LaunchAgents loaded, 13 cron entries, 28
  OpenClaw agent jobs and 5 recurring Claude tasks.
  ```
  launchctl list | grep -cE 'justinsmith|justinos|openclaw|paperclip|mnemo|gbrain'
  crontab -l | grep -cvE '^[[:space:]]*(#|$)'
  openclaw cron list --json
  ```
- **19 long-running services:** 13 LaunchAgent services holding a PID,
  plus two Postgres instances, Redis, Ollama, oMLX and the speech server.
- **Roughly 80 agents:** 9 on OpenClaw, 69 on Paperclip across 5 active
  companies, and a 4-agent fitness team. Paperclip holds 94 in all,
  counting archived companies and retired agents.
- **gbrain:** 17,723 pages, 48,734 chunks with 99.7% embedded on a local
  model, 5,666 links, 14,452 timeline entries and 9 sources (`gbrain
  stats`, `gbrain sources status`).
- **6 local models** across 3 local servers.
- **4 agent hosts** sharing one memory: Claude Code, Codex, Claude Desktop
  and OpenClaw.
- **8 voice-note categories**, filed automatically.
- **1 product program** run end to end: 29 gated issues, discovery
  through sprint plan, landing as committed code.

## Who built what

| Component | Origin | My part |
|---|---|---|
| OpenClaw | Open source | Run 9 agents and 28 scheduled agent jobs. Wrote their instructions, the Telegram routing and the `cc-local` launcher. |
| Paperclip | Open source | Run 5 active companies and 69 agents. Wrote the OpenRouter adapter and the role contracts. |
| gbrain | Open source ([garrytan/gbrain](https://github.com/garrytan/gbrain)) | Run it. Connected Gmail and six calendars, built the ingestion jobs, the embedding catch-up and the sync health check. Diagnosed and patched upstream bugs. |
| Mnemo Cortex | Open source ([GuyMannDude/mnemo-cortex](https://github.com/GuyMannDude/mnemo-cortex)) | Run it across four agent hosts, wired the hooks, and moved its nightly dream onto local models. |
| oMLX, Ollama, speech server | Open source | Host them, choose the models and route work to them. |
| Pipelines, routing policy, reliability layer | Mine | Email, meetings, voice, briefings, relationships, the accountability agent, the fitness coach, watchdogs, platform health, sync health. |

The classifier router is my prototype. The two-stage prompt-injection
scanner that appeared in an earlier version of this repo was not my work,
and it was removed.
