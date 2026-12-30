# ZERYNX NEXOR

**A next-generation cross-platform command environment.**

NEXOR is an independent product by ZERYNX. It is not a website dashboard for another service. The web edition and native desktop editions share one product identity and a common interface language, while native capabilities are exposed only through explicit, permission-aware desktop integrations.

## Editions
- **Web:** responsive browser edition for desktop, tablet and mobile.
- **Windows:** Windows 10 and 11 desktop application (planned).
- **macOS:** desktop application (planned).
- **Linux:** desktop application (planned).

## Current preview
The GitHub Pages build is an interactive UI prototype. Terminal commands and hardware/network telemetry are explicitly simulated in the browser preview; it does not execute host shell commands or claim privileged access. Native system integrations will be implemented in the desktop runtime with explicit user consent.

## Design direction
Neon-rich dark interface, modular command deck, terminal-first workflow, bilingual Persian/English localization with RTL/LTR support, responsive layouts, and extensible tools.

## Development
The web preview currently ships as a static page. Open `index.html` locally or use the GitHub Pages deployment workflow.

## Roadmap
1. Shared interface system and localization.
2. Native Tauri desktop bridge with permission-scoped commands.
3. Real system metrics and network diagnostics on supported desktop platforms.
4. Plugin API, workspace/file tools and configurable panels.
5. Automated tests, signed installers and multi-platform releases.

## Brand
ZERYNX · NEXOR — Built for the curious.
