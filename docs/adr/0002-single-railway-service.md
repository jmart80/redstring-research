# One persistent service on Railway, with no Supabase and no serverless runtime

## Status

Accepted

## Context

Every adopter deploys their own Instance (ADR 0001), so setup has to be achievable by someone who is not an engineer. The original brief named Supabase as the backend. Three facts shaped the choice:

- Researchers can take many minutes, and some can only be called by holding one connection open until they finish.
- Serverless runtimes cap how long a single invocation lives. Supabase Edge Functions stop at 150 to 400 seconds. Vercel Hobby functions stop at 300 seconds.
- The Report is a designed PDF, which is easiest to render with a headless browser.

Options considered:

1. Supabase only, with functions, a queue, and a scheduler.
2. Supabase plus a Docker container the adopter runs.
3. Vercel plus Supabase from a Deploy button, with Runs on Vercel Workflows.
4. Railway plus Supabase.
5. Railway only, from a one-click template.

## Decision

Option 5. The whole product is one long-running service deployed from a Railway template that also provisions a Postgres database and a storage bucket. Adopters never handle Docker, a terminal, or a second vendor account.

- The service runs the Stages, holds Researcher connections open, renders the PDF, serves the dashboard, exposes the HTTP and MCP endpoint, and connects to Slack over Socket Mode.
- The job queue is a Postgres table.
- Vendor keys are encrypted by the application with a secret the template generates at deploy time.
- Sign-in is built into the application. The first visitor creates the Owner login, and the Owner issues invite links to Members.

## Consequences

- Holding connections open keeps every Researcher that OpenRouter serves on OpenRouter, which preserves near-single billing. Options 1 and 3 would have forced some Researchers onto direct vendor keys.
- Setup is: click Deploy, open the URL, create the Owner login.
- Sign-in and key encryption are code this project owns, where Supabase would have supplied them.
- There is no hosted table editor. The dashboard has to expose enough of a Run to debug it.
- Losing the generated encryption secret means re-entering vendor keys.
- The project depends on Railway for its supported install path. The code itself is an ordinary long-running service and a Postgres database, so moving hosts later is a packaging job, not a rewrite.
- Supabase was rejected despite being the starting assumption because, once compute moved off it, it only added a second account and pasted values for each adopter.
