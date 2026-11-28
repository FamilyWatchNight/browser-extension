# Family Watch Night Extension Architecture

The extension runs across isolated Chrome contexts. Those contexts communicate through Chrome messaging APIs and persistent storage; they do not share ordinary JavaScript memory.

```mermaid
flowchart LR
    page["Web page + content script"] <-->|"tab messages"| popup["Popup"]
    page -->|"runtime messages"| worker["Service worker"]
    popup <-->|"named runtime port"| worker
    worker -->|"chrome.storage.sync"| settings["Shared extension settings"]
```

## Context ownership

- **Content script:** owns the page DOM and real `HTMLVideoElement` objects; reports serializable video snapshots and handles page commands.
- **Popup:** owns the temporary remote-control UI; coordinates shared state with the service worker and sends video commands to the active tab.
- **Service worker:** brokers runtime messages and popup connections; keeps volatile runtime state and restores persisted settings when it starts.
- **Options page:** edits settings persisted in `chrome.storage.sync`.

## Boundaries

- DOM elements stay in the content script's page context. Messages carry commands and serializable snapshots.
- Video snapshots are page-specific runtime state and must be rediscovered after navigation or worker restart.
- Settings are persisted in sync storage; service-worker memory is temporary.

For detailed startup and lifecycle walkthroughs, message vocabulary, and end-to-end flows, see [docs/architecture/extension-flows.md](./docs/architecture/extension-flows.md). For how the test fixtures model these boundaries, see [docs/testing/architecture.md](./docs/testing/architecture.md).
