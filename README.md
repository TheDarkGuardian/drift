# Drift

> Ekranı ve sesi okuyan, sen konuşurken harekete geçen bilgisayar kullanım ajanı.

A voice-and-screen computer-use agent for macOS, Windows and Linux (Windows and Linux in preview). You say what you want and Drift flies to the right spot on screen and does it.

Drift works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter, or a model running on your own machine. It streams your screen and your voice, starts acting while you are still talking, and hands quick judgments to a fast decision model so the large model only plans.

## How it works

- Your voice and screen are streamed to the brain.
- A fast decision model makes small judgments (is this the right window, did that click land, is the user still talking?).
- The main model plans the next step, not every step.
- Actions execute through the local client and come back as feedback.

Because decisions are split between a fast model and a planner, the loop feels immediate rather than turn-based.

## Features

- **Talk, it clicks** — open apps, navigate, fill forms, run multi-step tasks on screen.
- **Any model** — cloud providers, OpenRouter, or a local model.
- **Voice stays local on macOS** — speech recognition runs on the Mac, not in the cloud.
- **Live mode (preview)** — continuous interaction instead of one-shot commands.
- **MCP** — other agents can drive Drift through its MCP server.
- **Preview clients** — Windows MSI and Linux AppImage are built alongside the signed macOS DMG.
- **Command grammar** — short spoken commands map to deterministic actions.
- **Transparent boundary** — the docs list exactly what leaves your computer.

## Build and run

Requires Python 3.11+ (the brain and CLI) and Rust/Swift toolchains for the native clients.

```bash
make app        # Python brain + the macOS app, signed with a stable identity
make demo       # safe dry run with the scripted demo model, no API key
make doctor     # check permissions, keys and models
make test       # Python and Swift test suites
make dmg        # build dist/Drift.dmg with the brain inside
```

Set your model provider credentials as described below; `make doctor` reports what is missing.

```bash
make check-windows   # type-check the Windows backends from any OS
make check-linux     # type-check the Linux client from any OS
make ci              # lint, schema, tests, Rust, Swift, security
```

## Repository layout

| Path | Contents |
| --- | --- |
| `app/` | macOS app and Swift client |
| `src/` (Python package `freefall`) | Brain, planner, tool execution, CLI |
| `clients/` | Windows and Linux clients |
| `protocol/` | Wire protocol between brain and clients |
| `benchmarks/` | Speed benchmarks and raw runs |
| `docs/` | Architecture, safety and provider docs |

## License

MIT © 2026 TheDarkGuardian. See [LICENSE](LICENSE).
