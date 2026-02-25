# GSoC 2025 with Electron

<img width="1500" height="326" alt="gsoc 2025 large" src="https://github.com/user-attachments/assets/c4086673-d2e0-4b93-ba82-d8ca94cb05bb" />

## Project: Restore Electron Devtron Extension

**Organization:** [Electron](https://www.electronjs.org/)  
**Contributor:** [Hitarth Singh Rajput](https://github.com/hitarth-gg)  
**Mentors:** [@dsanders11](https://github.com/dsanders11), [@erickzhao](https://github.com/erickzhao), [@samuelmaddock](https://github.com/samuelmaddock), [@yangannyx](https://github.com/yangannyx)

---

## Summary

During **Google Summer of Code 2025**, [Devtron](https://github.com/electron/devtron) — a decade-old developer tool for Electron — was rewritten from scratch using modern frameworks and libraries. The original extension had become completely non-functional due to evolving APIs in Chrome and Electron, and the transition to [Manifest Version 3](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3).

The new Devtron tracks IPC events flowing between Electron's `main`, `renderer`, and `service worker` processes, and displays them in a clean DevTools panel built with React, TailwindCSS, and AG Grid.

## General Links

- 🌐 Google Summer of Code: https://summerofcode.withgoogle.com/
- ⚡ Electron: https://www.electronjs.org/
- 🔧 electron/devtron: https://github.com/electron/devtron
- 📌 GitHub Issue Tracking GSoC Progress: https://github.com/electron/devtron/issues/272
- 📄 Work Product Document: [Work Product.md](Work%20Product.md)

## Key Achievements

- ✅ Rewrote Devtron from JavaScript to **TypeScript**
- ✅ Migrated to **Manifest Version 3** Chrome extension format
- ✅ Used `Session` listeners to capture IPC events from all sources (frames, service workers)
- ✅ Tracked **response time** for `invoke` and `sendSync` calls using UUIDs
- ✅ Built a modern **React + TailwindCSS** DevTools panel with AG Grid virtualization
- ✅ Packaged in both **ESM and CommonJS** formats
- ✅ Set up a full **testing environment** with real Electron app integration
- ✅ Published 15+ merged pull requests across the coding period

## Pull Requests at a Glance

| PR | Description |
|----|-------------|
| [#265](https://github.com/electron/devtron/pull/265) | chore: initial setup with prototype |
| [#266](https://github.com/electron/devtron/pull/266) | chore: migrate to TypeScript |
| [#268](https://github.com/electron/devtron/pull/268) | feat: use Session to track IPCs and improve UI |
| [#271](https://github.com/electron/devtron/pull/271) | feat: remove need to manually call `monitorRenderer` |
| [#275](https://github.com/electron/devtron/pull/275) | feat: track response time of `invoke` and `sendSync` |
| [#284](https://github.com/electron/devtron/pull/284) | feat: add filtering support to event grid |
| [#291](https://github.com/electron/devtron/pull/291) | ci: run tests on Ubuntu and Windows |

> See the full list in [Work Product.md](Work%20Product.md#contributions).
