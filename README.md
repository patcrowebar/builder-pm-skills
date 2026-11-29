# Builder PM Skills

Claude skills for builder PMs: product-minded people building software with AI. By [Pat Crowe](https://github.com/patcrowebar) / Crowebar Labs.

AI made building cheap. But it forgets everything between sessions, drifts off scope, fills every gap with its own product decisions, and says it's done when it isn't. These skills help you build without losing control of what the AI is doing, and make better product decisions along the way.

The agent does the technical work; you own the product decisions. Every skill assumes product intelligence, not technical fluency, and every skill keeps what we know, what we're assuming, what it recommends and what you've decided clearly apart.

## Decide, Build, Prove

Every skill belongs to one of three stages. Each stage answers one question.

| Stage | The question it answers |
| --- | --- |
| Decide | Should we build this, and what exactly? |
| Build | Is the AI building what we decided, without us losing control? |
| Prove | Does it really work, and did it matter? |

## The first five

All five are v1 and in testing. Each one is safe to use on its own.

| Skill | Stage | What it does | Works in |
| --- | --- | --- | --- |
| [Problem Unpacker](skills/decide/unpack/) (`/unpack`) | Decide | Finds the real problem behind an idea, who has it, how strong the evidence is and the riskiest assumption, then says whether it's ready to brief | Claude chat and Claude Code |
| [Build Brief](skills/decide/build-brief/) (`/build-brief`) | Decide | Turns a defined problem into a one-screen assignment for an AI coding tool: what to build, what done looks like, what's not in this build, and who decided what | Claude chat and Claude Code |
| [Handoff](skills/build/handoff/) (`/handoff`) | Build | Starts and closes work sessions with an honest, one-screen note, snapshots and a resume prompt, so nothing is lost between sessions | Claude Code |
| [Stuck](skills/build/stuck/) (`/stuck`) | Build | Breaks a debugging spiral: stop, roll back, find the real cause, then fix one thing at a time | Claude Code |
| [Reality Check](skills/prove/reality-check/) (`/reality-check`) | Prove | Checks whether a feature the AI says is done really works, and separates what's verified from what's unverified, broken or faked | Claude chat and Claude Code |

**How they fit together:** unpack the idea, write the build brief, build with Handoff at the start and end of each session (and Stuck when a bug won't die), then reality check what got built. Build Brief defines what we intend to build. Reality Check establishes whether we built it.

## Coming soon

| Stage | Skill | What it will do |
| --- | --- | --- |
| Decide | Bet Review | Sets the smallest test and kill criteria for a new bet, or decides kill / park / push across all your bets |
| Decide | Stack Picker | Recommends a tech stack and explains the trade-offs in plain English |
| Decide | AI Feature Designer | Where AI belongs in the product, how it fails, what happens when it's wrong, and what it costs per user |
| Decide | Recommendation Challenger | Pressure-tests any AI recommendation: options considered, what supports it, why now |
| Build | Context Keeper | Sets up and maintains project memory (CLAUDE.md): short, current, no contradictions |
| Build | Prompt Sequencer | Breaks a brief into staged build prompts with checkpoints |
| Build | Code Explainer | "What will this change touch?" before a change, and "what did that change do?" after |
| Prove | Ship Gate | Is the whole product ready for these users? Lists what was found and what wasn't checked |
| Prove | AI Eval | Test cases, edge cases and grading rubrics for AI features |
| Prove | Signal Reader | Plans which few events to track before launch, and reads early usage and feedback after |
| Prove | Cause Finder | When a number moves, compares the competing explanations and names the cheapest test that tells them apart |
| Prove | Build Retro | What we learned, what we'd change, and which decisions to keep |
| Prove | Eng Packet | Shows engineers what's real, what's faked, the data model and the shortcuts taken |

## Extras

Useful skills that sit outside the core Decide / Build / Prove loop. They live in [`extras/`](extras/).

| Skill | What it does |
| --- | --- |
| [build-to-learn](extras/build-to-learn/) | Decision-first experiment coach. Finds the riskiest belief behind a bet, recommends the one test worth running (or tells you to just decide), and reviews the results honestly afterward |
| [ux-review](extras/ux-review/) | Reviews or shapes a product experience against a UX thesis of 8 principles and 4 AI-native expectations: full and quick reviews, spec requirements, build-prompt hardening, trade-off calls, AI feature audits and measurement plans |
| [crowebar-no-ai-slop](extras/crowebar-no-ai-slop/) | Edits drafts into sharper, more human writing while keeping the writer's voice, or flags AI-slop patterns without rewriting. Includes a small Python scanner that checks every number, date and link survives the edit |

## Install

Each skill's README has copy-paste install steps. In short:

- **Claude chat (claude.ai or the desktop app):** turn on **Code execution and file creation** under Settings > Capabilities. Download the skill's folder, zip the folder itself (not the files inside it), then upload it under **Customize > Skills**.
- **Claude Code:** paste the install prompt from the skill's README. Or copy the folder yourself:

```bash
git clone https://github.com/patcrowebar/builder-pm-skills.git
mkdir -p ~/.claude/skills
cp -r builder-pm-skills/skills/decide/unpack ~/.claude/skills/
cp -r builder-pm-skills/skills/decide/build-brief ~/.claude/skills/
cp -r builder-pm-skills/skills/build/handoff ~/.claude/skills/
cp -r builder-pm-skills/skills/build/stuck ~/.claude/skills/
cp -r builder-pm-skills/skills/prove/reality-check ~/.claude/skills/
```

The command is the folder name: `/unpack`, `/build-brief`, `/handoff`, `/stuck`, `/reality-check`. Skills also start on their own when what you say matches them ("unpack this", "write the build brief", "where was I", "we're going in circles", "reality check this").

## What's in a skill folder

- `SKILL.md`: the instructions Claude follows
- `README.md`: the human guide, with install steps
- `templates/`: the format of what the skill produces
- `examples/`: sample runs, including one bad example with notes on why
- `evals/evals.json`: test cases plus a checklist every run must pass, for checking a skill still works after you change it

## Repo structure

```
builder-pm-skills/
├── skills/
│   ├── decide/
│   │   ├── unpack/
│   │   └── build-brief/
│   ├── build/
│   │   ├── handoff/
│   │   └── stuck/
│   └── prove/
│       └── reality-check/
└── extras/
    ├── build-to-learn/
    ├── ux-review/
    └── crowebar-no-ai-slop/
```

## Feedback

Found a case where a skill gave bad advice? Open an issue with the prompt you used and what you expected. Those cases become new evals.

Pull requests aren't being accepted right now. Issues and suggestions are welcome.

## License

[MIT](LICENSE). `crowebar-no-ai-slop` also includes MIT-licensed material from Peter Yang's [no-ai-slop](https://github.com/petergyang/no-ai-slop) and Ruben Hassid's Humanizer; see its [NOTICE.md](extras/crowebar-no-ai-slop/NOTICE.md).
