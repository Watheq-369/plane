---
name: Documentation gap report
about: Report a missing, incorrect, or ambiguous section in the Plane self-hosting documentation
title: "[docs-gap] <short description>"
labels: ["documentation", "self-hosting", "docs-gap"]
assignees: []
---

<!--
Use this template to report gaps in the self-hosting documentation.
A "gap" is anything that causes a setup step to fail or produce unexpected behaviour
because the docs are incomplete, incorrect, or ambiguous.

Before filing: check the existing env-variable-reference.md and docker-setup-guide.md
to confirm the gap has not already been addressed.
-->

## Gap summary

<!-- One sentence: what is missing or wrong? -->

## Affected document(s)

<!-- Check all that apply -->

- [ ] `docs/self-hosting/docker-setup-guide.md`
- [ ] `docs/self-hosting/env-variable-reference.md`
- [ ] `apps/api/.env.example`
- [ ] `deployments/aio/community/variables.env`
- [ ] `docker-compose.yml`
- [ ] Other: <!-- specify -->

## Gap type

<!-- Check one -->

- [ ] Missing environment variable (present in code but not documented)
- [ ] Incorrect default value documented
- [ ] Missing setup step
- [ ] Ambiguous or misleading instruction
- [ ] Missing troubleshooting entry
- [ ] Other: <!-- specify -->

## Environment variable name (if applicable)

```
VARIABLE_NAME=
```

## Current state

<!-- Quote the existing documentation verbatim, or state "not documented". -->

## Correct state

<!-- What should the documentation say? Include the correct default value, type, and required/optional status if this is a variable gap. -->

## How you discovered this gap

<!-- e.g. "Following docker-setup-guide.md from scratch on Ubuntu 22.04; step X failed with error Y" -->

## Severity

<!-- Check one -->

- [ ] Blocks first-time setup (deployment cannot reach a working state without this info)
- [ ] Causes unexpected behaviour after setup (feature silently broken)
- [ ] Minor (incorrect detail, no operational impact)

## Plane version

<!-- Output of: docker compose exec api python manage.py version, or the image tag you used -->

## Host environment

- OS:
- Docker version:
- Docker Compose version:
- Deployment type (bare Docker Compose / AIO / Kubernetes / other):

## Additional context

<!-- Logs, screenshots, or anything else that helps reproduce the gap. -->
