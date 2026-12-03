# Houseplant Matchmaker

An agentic recommendation experience that helps people find houseplants that fit their space, lifestyle, and taste.

[**Try the live demo →**](https://houseplant-matchmaker.vercel.app/)

<!-- TODO: add a screenshot of the split-screen chat + observability view here, e.g. ![Houseplant Matchmaker](docs/screenshot.png) -->

## Product overview

Houseplant Matchmaker explores how a conversational, tool-using agent can simplify a decision with several competing constraints. Instead of working through filters or a fixed questionnaire, you describe your situation in plain language, explore recommendations, and refine them through conversation.

The interface pairs the chat with a live observability panel that makes the agent's tool calls, their results, token usage, and a running cost estimate visible as it works.

## Product hypothesis

A context-aware agent can lower the effort of a multi-constraint decision while helping people understand the tradeoffs behind a recommendation. The project also explores how agent observability supports transparency, debugging, and trust.

## Product and architecture decisions

The scope is deliberately bounded: roughly 120 plants and four purpose-built tools.

- **Focused agent design** - a bounded dataset and toolset, chosen to balance recommendation quality, complexity, latency, and cost.
- **Grounded recommendations** - answers come from real plant data, not the model's general knowledge alone.
- **Observability by design** - visible tool execution, results, token usage, and cost, so the agent's behavior can be inspected rather than taken on faith.
- **Operational guardrails** - rate limits and API spend caps to keep a public AI demo affordable.
- **Lean scope** - the core recommendation experience over accounts, persistence, and adjacent features.

## How it works

The agent reasons across six dimensions - light, water tolerance, pets, space, experience, and priority - plus two qualitative ones: aesthetic preference and tolerance for care mistakes.

It uses four tools to filter the dataset, compare options, and explain tradeoffs, and returns recommendations as cards with images, key attributes, and short reasoning.

The observability panel surfaces each tool call, its result, and running token usage with an estimated session cost, in real time.

## What the demo lets you probe

The live demo is a way to see how the agent handles real decision-making - not a set of published results:

- **Constraint handling** - can it reconcile several competing requirements at once?
- **Context retention** - does it adapt when you change your mind mid-conversation?
- **Grounding** - are recommendations relevant and tied to the dataset?
- **Tool use** - does it select and call the right tools?
- **Cost** - what does a given interaction cost in tokens?

### Try these

| Scenario | Example |
|---|---|
| Compound constraints | "I have a north-facing window, two cats, I travel a lot, and I want something that looks impressive." |
| Context adaptation | Ask for low-light plants, then "what if I had more light?" |
| Comparison | Pick two recommended plants and ask the agent to compare them. |

## Technical stack

- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS
- **AI:** Anthropic API (Claude Sonnet)
- **Data:** Static JSON dataset
- **Infrastructure:** Vercel

Built with an AI-assisted development workflow using Claude Code.

## Behind the build

- [Product requirements and architecture](https://github.com/mb0726/houseplant-matchmaker/blob/main/docs/01_build_prd.md)
- [Guardrails and product tradeoffs](https://github.com/mb0726/houseplant-matchmaker/blob/main/docs/02_guardrails.md)

## Scope and limitations

- ~120 plants; not a comprehensive botanical database.
- Session-based, with no accounts or persistence.
- No image analysis, plant diagnosis, or care scheduling.
- Usage and spending limits apply to the public demo.

## Local development

```bash
git clone https://github.com/mb0726/houseplant-matchmaker.git
cd houseplant-matchmaker
npm install
cp .env.example .env.local
# Add your ANTHROPIC_API_KEY to .env.local
npm run dev
```

## License

MIT
