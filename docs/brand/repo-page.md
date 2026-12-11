# GitHub repo page

Everything to paste into the repository's settings. The README is the page body and lives at the repo root.

## Repository name

```
redstring-research
```

## About

Description:

```
Open source, self-hosted deep research. Sends one brief to six AI researchers, verifies every claim against its source, and writes one PDF report.
```

Website: leave empty until the first release. Then use the Railway template URL.

Topics:

```
deep-research
research-agent
ai-agents
multi-model
fact-checking
source-verification
competitive-analysis
market-research
openrouter
perplexity
gemini
claude
grok
exa
mcp
slack-app
self-hosted
railway
typescript
postgres
```

In the About panel, untick Releases, Packages, and Deployments until there is something to show.

## Social preview

Settings, General, Social preview. Upload `docs/brand/social-preview.jpg`.

## Features

| Feature | Setting |
|---|---|
| Issues | On |
| Discussions | On |
| Wiki | Off. Docs live in the repo. |
| Projects | Off |
| Sponsorships | Your choice |

## Pull requests

- Allow squash merging only.
- Automatically delete head branches.

## Branch protection for main

- Require a pull request before merging.
- Require status checks to pass. Add the test and lint checks once CI exists.

## First commit

The files in this starter are the first commit: `README.md`, `PLAN.md`, `CONTEXT.md`, `AGENTS.md`, `LICENSE`, `docs/`, and `templates/`.

Suggested message:

```
Add design: plan, glossary, decisions, and brief templates
```

## Before making the repo public

- Run the public-safety scan described in `AGENTS.md`.
