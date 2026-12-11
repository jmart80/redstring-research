# Self-hosted Instances instead of a hosted multi-customer service

## Status

Accepted

## Context

Redstring Research is published as an open source repository. Individuals, small teams, and companies will each use it. Every one of them brings their own vendor keys and connects their own Clients.

Two shapes were possible. One hosted service where everyone signs up and stores keys with us, or a repository that each adopter deploys for themselves.

## Decision

Each adopter deploys their own Instance. An Instance has its own database, credentials, Members, Runs, and Reports, and shares nothing with any other Instance. There is no sign-up, no billing, and no central service.

Inside an Instance there is one Owner, who manages credentials and settings, and any number of Members, who share those credentials and one Run history.

## Consequences

- Vendor keys never leave the adopter's own infrastructure, so the project carries no custody of other people's secrets or research.
- Setup has to be simple enough for a non-engineer to complete, because every adopter does it once. Deployment simplicity becomes a first-order design constraint.
- There is no per-customer isolation to build. A team that wants separation between groups deploys two Instances.
- Turning this into a hosted product later would mean adding sign-up, per-customer key storage, usage metering, and data isolation. None of the v1 schema assumes those.
- Everything in the repository is public, including Brief Templates and prompts.
