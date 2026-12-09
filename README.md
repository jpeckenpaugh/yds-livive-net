<p align="center">
  <a href="https://www.livive.net/">
    <img src="docs/assets/livive-banner.png" alt="Livive — interactive portfolio of games, AI/ML, vision, language, and dev tools" width="100%">
  </a>
</p>

# yds-livive-net

**You Don't Say** is a local-first, listen-first interactive conversation reader for language learners. Follow a ten-beat English/Spanish dialogue, choose what each speaker says next, and watch later lines bend to your choices — all in the browser, with no server and no API keys.

[![CI](https://github.com/jpeckenpaugh/yds-livive-net/actions/workflows/deploy.yml/badge.svg)](https://github.com/jpeckenpaugh/yds-livive-net/actions/workflows/deploy.yml)
[![Live demo](https://img.shields.io/badge/demo-yds.livive.net-brightgreen)](https://yds.livive.net/)

**▶ [Try it in the browser](https://yds.livive.net/)** — hear the conversation, hover any word for a gloss, and choose the next line.

<p align="center">
  <a href="https://yds.livive.net/">
    <img src="docs/assets/demos/latest/demo.gif" alt="30-second You Don't Say demo: listening to the dialogue, choosing a branch, hearing it resolve, and replaying with a different choice" width="100%">
  </a>
</p>
<p align="center"><sub>30-second demo · <a href="https://yds.livive.net/">Try it live</a> · <a href="https://www.livive.net/p/yds-livive-net/">Livive project page</a></sub></p>

## What it is

- **Listen first, read second.** A ten-beat English/Spanish conversation with four decision points; text and audio languages toggle independently, and any word reveals a gloss.
- **Choices bend, not fork, the story.** A choice sets variables that later lines interpolate, so one timeline resolves differently; the road not taken stays visible as a replayable ghost.
- **"What if" replay.** Swap one decision after the fact and hear the whole conversation resolve another way.
- **Runs locally.** Static Preact SPA with no server, API keys, or runtime translation; speech uses OS voices or Supertonic ONNX via WebGPU/WASM, fetched from pinned revisions and cached.
- **Verified, not vibes.** Contract checksums, lint/typecheck, vocabulary and bake gates, bundle/asset checks, Vitest, Playwright, and WCAG 2.2 AA coverage.

## Quick start

Requires Node 22 or newer (`.nvmrc`).

```sh
npm ci
npm run dev
```

Run the full verification gate (contracts, formatting, lint, typecheck, vocabulary, bake check, unit tests, build, bundle and asset checks):

```sh
npm run check
```

Run unit tests or Playwright E2E tests individually:

```sh
npm test
npm run e2e
```

Build and serve the production bundle in Docker:

```sh
docker compose -f docker/compose.yaml up --build
```

## Documentation

| Doc                                                  | Contents                                                              |
| ---------------------------------------------------- | --------------------------------------------------------------------- |
| [Design specs](docs/design/README.md)                | Index, precedence, and locked decisions for D1–D7                     |
| [Concept narrative](docs/concept.md)                 | Core loop, three text channels, and variable-seeded branching model   |
| [Domain model](docs/design/D2-domain-model.md)       | Authored schema, timeline resolution, variants, and diagnostics       |
| [Engines & TTS](docs/design/D3-engines.md)           | Speech-synthesis and Supertonic adapters, caching, and model registry |
| [UI & accessibility](docs/design/D4-ui.md)           | Component tree, store, playback timing, WCAG 2.2 AA, and i18n         |
| [Content & bake](docs/design/D6-content-and-bake.md) | Authoring format, bake pipeline, review policy, and coverage          |
| [Tooling & CI](docs/design/D5-tooling.md)            | Scripts, checks, test projects, and CI contract                       |
| [Clean-room record](docs/legal/clean-room-record.md) | Provenance, third-party components, and licences                      |

## Project layout

```
src/       Preact UI, domain model, and TTS engines
docs/      design specs, concept narrative, legal record, demo GIF
tools/     bake pipeline, contract/bundle/asset checks, test runner
test/      Vitest suites for domain, engines, UI, tools, and bake
scripts/   showcase recorder and capture config
config/    default runtime settings
docker/    nginx image and compose file
demos/     recorded showcase video, thumbnail, and gallery stills
public/    static files and CNAME
vendor/    vendored sherpa-onnx runtime
```

## License

No license file is present in this repository. The source is publicly viewable, but no license is granted for reuse, modification, or redistribution. Third-party components and their terms are recorded in the [clean-room record](docs/legal/clean-room-record.md).

---

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/yds-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/yds-livive-net)
