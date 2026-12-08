[![Livive](docs/assets/livive-banner.png)](https://www.livive.net/)

# You Don't Say

An offline, listen-first interactive conversation reader for language learners — live at [yds.livive.net](https://yds.livive.net/).

You hear two people talking. At key moments the conversation pauses and you choose what one of them says next, guiding the dialogue rather than just reading it. Hover any word for a gloss, and toggle which language you read and which language you hear independently.

[![You Don't Say demo](docs/assets/demos/latest/demo.gif)](https://yds.livive.net/)

## Quick Start

```bash
npm ci
npm run dev
```

Run the full verification gate (contracts, formatting, lint, typecheck, vocabulary, bake check, unit tests, build, bundle & asset checks):

```bash
npm run check
```

Run unit tests or Playwright E2E tests individually:

```bash
npm test
npm run e2e
```

## Docker

```bash
docker compose -f docker/compose.yaml up --build
```

## Documentation

- [Design Specifications (`docs/design/README.md`)](docs/design/README.md) — architecture and locked decisions (`D1`–`D7`)
- [Concept Narrative (`docs/concept.md`)](docs/concept.md) — core loop, three text channels, and variable-seeded branching model
- [Configuration (`config/default.json`)](config/default.json) — default runtime settings

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/yds-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/yds-livive-net)
