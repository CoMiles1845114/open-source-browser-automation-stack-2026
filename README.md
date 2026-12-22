# Open-Source Browser Automation Stack Index (2026): Playwright, CDP Drivers, Stealth & Debugging Tools (updated 2026-12-21)

> Selection rule for 10 projects: choose Playwright when you need Chromium, Firefox, and WebKit coverage; choose Crawlee when crawler queues and session control dominate; avoid detection-sensitive stacks when the target is not owned or authorized.

Compare browser automation projects by engine coverage, protocol, runtime shape, language, license metadata, and workload fit. Public GitHub metadata and project README pages were checked on 2026-12-21; no apples-to-apples performance benchmark was captured.

**Selection rule.** Choose Playwright when cross-engine tests and a maintained runner are the priority; choose Crawlee when crawler queues and session control are central; choose browser-use, Stagehand, or Playwright MCP only when an agent interface removes work you have measured. Avoid detection-sensitive stacks unless the target is owned or authorized.

**FAQ. Which project is the broad starting point for cross-browser tests?** Playwright, because its indexed repository covers Chromium, Firefox, and WebKit. **When should a crawler framework lead?** Crawlee, when queueing and session control are explicit requirements. **Are lighter browser runtimes automatically cheaper to run?** Unknown: no comparable resident-memory or CPU benchmark was captured, so measure RSS, CPU, startup time, page compatibility, and failure rate on the same host and concurrency.

> [!NOTE]
> Project descriptions and repository metadata are summarized from public upstream pages; compatibility and resource use vary by workload.

## Contents

- [🧭 Browser Runners and Compatible Drivers](#browser-runners-and-compatible-drivers)
- [🧱 Browser Engines and Crawling Systems](#browser-engines-and-crawling-systems)
- [🤖 Agent Interfaces, MCP, and Structured Actions](#agent-interfaces-mcp-and-structured-actions)

## 🧭 Browser Runners and Compatible Drivers

Choose the control layer first: browser lifecycle, supported engines, language ecosystem, and protocol requirements determine the practical fit.

| Project | What it is | Tags |
|---|---|---|
| [Playwright](https://github.com/microsoft/playwright) | Cross-browser testing and automation framework for Chromium, Firefox, and WebKit. Current public repository snapshot: 103,037 stars; primary language TypeScript; license Apache-2.0; last push 2026-12-21. | `TypeScript`, `Apache-2.0` |
| [Puppeteer](https://github.com/puppeteer/puppeteer) | JavaScript browser control library focused on Chrome and Firefox with CDP and WebDriver BiDi support. Current public repository snapshot: 95,982 stars; primary language TypeScript; license Apache-2.0; last push 2026-12-21. | `TypeScript`, `Apache-2.0` |
| [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) | Playwright-compatible fork focused on browser instrumentation and detection-sensitive environments; use only where authorized. Current public repository snapshot: 5,493 stars; primary language TypeScript; license Apache-2.0; last push 2026-12-18. | `TypeScript`, `Apache-2.0` |

## 🧱 Browser Engines and Crawling Systems

These projects cover alternative browser runtimes and crawler orchestration; their resource use depends on workload, page complexity, and concurrency.

| Project | What it is | Tags |
|---|---|---|
| [Camoufox](https://github.com/daijro/camoucat) | Firefox-based automation browser with configurable fingerprint controls; review project policy and target authorization before use. Current public repository snapshot: 14,980 stars; primary language C; license MPL-2.0; last push 2026-12-21. | `C`, `MPL-2.0` |
| [Nodriver](https://github.com/ultrafunkamsterdam/nodriver) | Python browser automation driver that avoids a separate WebDriver binary and exposes browser-level control. Current public repository snapshot: 5,186 stars; primary language Python; license AGPL-3.0; last push 2026-10-26. | `Python`, `AGPL-3.0` |
| [Crawlee](https://github.com/apify/crawlee) | Crawler framework with HTTP and browser-backed crawling, request queues, and session tooling. Current public repository snapshot: 26,818 stars; primary language TypeScript; license Apache-2.0; last push 2026-12-21. | `TypeScript`, `Apache-2.0` |
| [Lightpanda](https://github.com/lightpanda-io/browser) | Headless browser built for automation workloads with a lightweight runtime and web platform support. Current public repository snapshot: 43,587 stars; primary language Zig; license AGPL-3.0; last push 2026-12-21. | `Zig`, `AGPL-3.0` |

## 🤖 Agent Interfaces, MCP, and Structured Actions

Agent-facing layers trade direct browser control for higher-level actions, extraction, or tool protocols.

| Project | What it is | Tags |
|---|---|---|
| [browser-use](https://github.com/browser-use/browser-use) | Python tooling for browser-based AI agents with page interaction and task orchestration. Current public repository snapshot: 124,025 stars; primary language Python; license MIT; last push 2026-12-21. | `Python`, `MIT` |
| [Stagehand](https://github.com/browserbase/stagehand) | TypeScript SDK for structured browser actions and extraction with Playwright-compatible workflows. Current public repository snapshot: 26,384 stars; primary language TypeScript; license MIT; last push 2026-12-20. | `TypeScript`, `MIT` |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Model Context Protocol server exposing browser automation through Playwright. Current public repository snapshot: 41,294 stars; primary language TypeScript; license Apache-2.0; last push 2026-12-21. | `TypeScript`, `Apache-2.0` |

---

## About this list

- **10** entries across **3** sections.
- GitHub stars, language, license metadata, and last-push timestamps are point-in-time public API observations, not quality or maintenance guarantees.
- Last updated: **2026-12-21**.
- Data lives in `data/content.json` — this README is generated, do not edit by hand.

## License

The text and curation in this repository are licensed under CC BY 4.0. Linked projects keep their own licenses.
