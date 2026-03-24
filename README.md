# Adaptive OS

> A personal operating layer that learns how you work, predicts what you need next, and takes action on your behalf — without being asked.

---

## The premise

Every productivity tool ever built assumes you know what you need and asks you to configure it. Adaptive OS inverts that assumption.

It observes. It learns. It acts.

Over time, it builds a model of *you* — your rhythms, your priorities, your patterns of focus and drift — and starts making decisions that you would have made anyway, except faster and without the cognitive overhead of making them.

This is not an assistant you talk to. It's infrastructure that runs underneath everything else.

---

## How it's different from an AI assistant

| AI Assistant | Adaptive OS |
|---|---|
| Reactive — waits for input | Proactive — acts on observed patterns |
| Stateless — forgets between sessions | Stateful — memory compounds over time |
| General-purpose | Personalized — trained on your behavior |
| You prompt it | It prompts you only when necessary |
| A tool you use | Infrastructure that runs beneath your tools |

---

## What it does

**Protects your deep work.**
Reads your context state from [ContextCore](https://github.com/OscarLeal7/context-core). When you enter deep focus, it silences notifications, blocks your calendar, and sets your Teams status automatically. When the session ends, it restores everything.

**Predicts your next task.**
After enough observation, it learns which tasks you gravitate toward at which times — and surfaces the right one before you open your task manager. Not a reminder. A prediction.

**Manages your communication load.**
Learns which messages require your immediate attention and which don't, based on sender, content patterns, and your historical response times. Surfaces the urgent. Defers the noise.

**Generates your daily brief.**
Every morning: what's on your calendar, what needs your attention, what you left unfinished yesterday, and what the model thinks you should prioritize — with reasoning.

**Learns from your corrections.**
When you override a decision, the model updates. Every correction is a training signal. The longer you use it, the fewer corrections you make.

---

## Architecture

```
adaptive-os/
├── core/                        # The brain — Node.js / TypeScript
│   └── src/
│       ├── observer/            # Subscribes to ContextCore events
│       │   └── context.subscriber.ts
│       ├── memory/              # Long-term behavioral memory
│       │   ├── memory.store.ts  # pgvector — stores patterns as embeddings
│       │   └── recall.ts        # Retrieves relevant past behavior
│       ├── planner/             # Decision engine
│       │   ├── planner.ts       # Builds action plan from context + memory
│       │   └── actions/         # Executable action definitions
│       │       ├── focus.guard.ts      # Protect deep work sessions
│       │       ├── task.predictor.ts   # Surface next task
│       │       ├── comms.filter.ts     # Triage messages
│       │       └── brief.generator.ts  # Daily brief
│       ├── learner/             # Feedback loop
│       │   ├── trainer.ts       # Updates model on corrections
│       │   └── signals.ts       # Extracts training signals from behavior
│       └── scheduler/           # Cron jobs + event triggers
│           └── scheduler.ts
│
└── web/                         # Next.js dashboard
    └── src/
        ├── app/
        └── components/
            ├── Brief/           # Daily brief UI
            ├── Timeline/        # Behavioral timeline
            └── Corrections/     # Override history + model feedback
```

---

## The learning loop

This is the core mechanism that separates Adaptive OS from a rules-based automation tool.

```
[ observe ]  →  [ predict ]  →  [ act ]  →  [ measure ]  →  [ learn ]
                                                  ↑                ↓
                                            [ correction ]  →  [ retrain ]
```

Every action the system takes is logged with the context that triggered it. If you override the action, that override is a labeled training example: *"in this context, the right action was X, not Y."*

Over weeks, the planner stops being a heuristic and becomes a personalized model. The system learns that you do your best work between 10am and 1pm, that messages from three specific people always need same-day responses, that you avoid tasks tagged "admin" until Friday — and it adjusts accordingly.

---

## ContextCore integration

Adaptive OS is built on top of [ContextCore](https://github.com/OscarLeal7/context-core). It subscribes to the Context API WebSocket and reacts to state transitions in real time.

```typescript
// Subscribe to context state changes
const ws = new WebSocket('ws://localhost:3001/context/live')

ws.on('message', async (data) => {
  const { payload } = JSON.parse(data.toString())

  if (payload.state === 'deep_work' && payload.confidence > 0.85) {
    await planner.execute('focus.guard', { activate: true, context: payload })
  }

  if (payload.state === 'idle' && payload.signals.idle_minutes > 10) {
    await planner.execute('task.predictor', { context: payload })
  }
})
```

ContextCore provides the *what* — what you're doing right now. Adaptive OS provides the *so what* — what should happen because of it.

---

## The planner

The planner is the decision layer. It receives a context snapshot, queries behavioral memory for relevant past patterns, and decides which action to execute.

```typescript
interface PlannerInput {
  context:  StateSnapshot       // from ContextCore
  memories: BehaviorMemory[]    // retrieved from pgvector
  time:     Date
  calendar: CalendarEvent[]
}

interface PlannerOutput {
  action:     Action
  confidence: number
  reasoning:  string            // logged for correction UI
}
```

The reasoning string is important — every decision the system makes is explainable. The dashboard shows you *why* it did what it did, so corrections are informed rather than blind.

---

## Stack

- **Core**: Node.js · TypeScript
- **Context layer**: ContextCore (WebSocket subscriber)
- **Memory**: Supabase · pgvector · OpenAI text-embedding-3-small
- **AI**: Claude API (planner reasoning + daily brief)
- **Integrations**: Microsoft Graph (Teams, Outlook) · Google Calendar
- **Queue**: GCP Pub/Sub
- **Deploy**: GCP Cloud Run
- **Dashboard**: Next.js 14 · Tailwind

---

## Quick start

```bash
git clone https://github.com/OscarLeal7/adaptive-os
cd adaptive-os
npm install

cp .env.example .env
# Requires ContextCore running on localhost:3001

npm run dev
```

> Adaptive OS requires [ContextCore](https://github.com/OscarLeal7/context-core) running locally. It subscribes to the Context API on startup and will not function without it.

---

## Roadmap

- [x] Core architecture + observer
- [x] ContextCore integration (WebSocket)
- [x] Focus guard (deep work protection)
- [ ] Task predictor
- [ ] Communication filter (Teams + Outlook)
- [ ] Long-term memory pipeline (pgvector)
- [ ] Learning loop v1 (correction → training signal)
- [ ] Daily brief generator (Claude API)
- [ ] Next.js dashboard
- [ ] ML planner v2 (replaces heuristic planner)

---

## Design principles

**Minimize interruptions.**
The system acts silently by default. It surfaces information or asks for input only when confidence is below threshold or the stakes are high enough to warrant it.

**Explainability over accuracy.**
Every decision is logged with its reasoning. A correct decision you don't understand is less valuable than a slightly wrong one you can correct and teach from.

**Local-first.**
The observer, planner, and learner run locally. Cloud is used for storage and heavy inference only. Your behavioral data does not leave your infrastructure.

**Composable.**
Actions are independent modules. Disable what you don't want. Build new actions against the same planner interface. The system grows with you.

---

## Relationship to ContextCore

```
ContextCore          →   what are you doing right now?
Adaptive OS          →   what should happen because of it?
```

These are two separate projects intentionally. ContextCore is infrastructure — a protocol anyone can build on. Adaptive OS is one opinionated application built on top of it. You could build something completely different on the same foundation.

---

## License

MIT
