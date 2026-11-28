# Extension Lifecycles and Communication Flows

This guide follows messages and state across the extension's isolated Chrome contexts. The source code and manifest are authoritative for current entry points, permissions, and message contracts.

## Startup and lifecycles

### Extension startup

1. Chrome reads the manifest and registers the service worker, content script, popup, and options page.
2. The build tool resolves the extension entry points.
3. Chrome starts the service worker when needed; it initializes runtime state and loads persisted settings.
4. Matching pages receive the content script at `document_end`.
5. The content script registers its message listener, scans for videos, and installs DOM and iframe observers.

### Content script

The content script runs in the matching web page and can inspect its DOM and video elements. It can also inspect same-origin iframe documents; browser security prevents access to cross-origin iframe documents. When page structure changes, observers schedule a debounced rescan. Discovered videos receive IDs and media listeners; removed videos are removed from the content script's internal map and have their listeners cleaned up.

Playback and metadata events schedule debounced snapshot updates. The snapshots are sent to the service worker; they do not contain the DOM elements.

### Popup

The popup is short-lived and may close as soon as the user focuses elsewhere. On opening, it connects to the service worker with a named port, requests shared state, and listens for state broadcasts. It also queries the active tab and asks its content script to discover videos. The popup retries discovery while the content script initializes. Closing the popup disconnects the port.

### Service worker

The service worker is event-driven and Chrome may stop it while idle. Its memory is temporary: persisted settings are loaded when it starts, while page-specific video state must be discovered again. A popup port exists only while the popup is open.

## Communication vocabulary

### One-shot runtime messages

`chrome.runtime.sendMessage(message)` sends one message through the extension runtime. A receiver handles it with `chrome.runtime.onMessage.addListener(...)`. The listener receives the payload, sender metadata, and a response callback. Returning `true` indicates that the response may be sent asynchronously.

The content script uses this path to send video state updates to the service worker.

### Tab messages

`chrome.tabs.sendMessage(tabId, message)` sends a one-shot message to the content script in a specific tab. The popup uses this path for video discovery and playback commands. These commands go directly to the content script, not through the popup port or service worker.

### Sender tab

In a service-worker runtime message listener, `sender.tab` identifies the tab associated with a message, when one exists. The worker can use `sender.tab.id` to address that page. Messages from extension pages such as the popup may not have a tab.

### Ports

A `chrome.runtime.Port` is a named, long-lived connection. The popup creates its port with `chrome.runtime.connect(...)`; the service worker receives it through `chrome.runtime.onConnect`. Both ends can send messages and listen for messages. The `onDisconnect` event lets the worker stop broadcasting to a closed popup.

A port request is an application message over that connection, such as `REQUEST_STATE`. It is distinct from a one-shot `chrome.runtime.sendMessage`.

## End-to-end flows

### Video discovery

```mermaid
sequenceDiagram
    participant Popup
    participant Chrome as Chrome tabs API
    participant Content as Content script
    Popup->>Chrome: Query active tab
    Chrome-->>Popup: Active tab ID
    Popup->>Chrome: Send GET_VIDEO_ELEMENTS to active tab
    Chrome->>Content: Deliver tab message
    Content->>Content: Scan for videos
    Content-->>Chrome: Video snapshots
    Chrome-->>Popup: Return video snapshots
    Popup->>Popup: Display snapshots
```

An early failure or empty response can mean the content script is not ready yet, rather than that the page has no videos.

### Playback and metadata updates

```mermaid
sequenceDiagram
    participant Video as Video element
    participant Content as Content script
    participant Worker as Service worker
    participant Popup
    Video-->>Content: Media event
    Content->>Content: Create serializable snapshot
    Content->>Worker: VIDEO_STATE_UPDATE
    Worker->>Worker: Update runtime state
    Worker-->>Popup: STATE_UPDATED over popup port
    Popup->>Popup: Refresh displayed snapshots
```

### Interactive commands

```mermaid
sequenceDiagram
    actor User
    participant Popup
    participant Chrome as Chrome tabs API
    participant Content as Content script
    User->>Popup: Select video and command
    Popup->>Chrome: Send command to active tab
    Chrome->>Content: Deliver tab message
    Content->>Content: Resolve video ID and perform operation
    Popup->>Chrome: Request fresh snapshots
    Chrome->>Content: GET_VIDEO_ELEMENTS
    Content-->>Chrome: Video snapshots
    Chrome-->>Popup: Return video snapshots
```

The video ID is an identifier; the actual element remains inside the content script's page context.

### Screenshot capture

The popup asks the content script to capture the selected video. The content script draws the video to a canvas and returns an image data URL; the popup downloads the image.

### Settings and state

Persisted settings live in `chrome.storage.sync`; detected videos and other runtime state live in the service worker's store. Setting changes are persisted and synchronized through Chrome storage. Video snapshots are not persisted because they are page-specific and may become invalid after navigation.

## Architectural boundary

- The content script owns the page and real video elements.
- The popup owns the temporary user interface.
- The service worker coordinates contexts and owns shared runtime state.
- Sync storage owns settings that must survive restarts.
- Messages carry snapshots and commands, not DOM elements or shared in-memory objects.
