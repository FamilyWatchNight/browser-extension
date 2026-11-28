# Test Fixture Boundaries

Unit and component tests run with jsdom and a fake Chrome fixture. The fixture records Chrome API listeners and lets tests invoke them directly; it does not start a real browser process.

This makes the unit suite useful for verifying message contracts and lifecycle behavior in isolation, including:

- Content-script discovery and video event handling.
- Service-worker message routing, state updates, and popup-port broadcasts.
- Popup behavior against mocked tabs, messages, and ports.

Browser tests run separately with Playwright and fixture web servers. Use them for behavior that depends on a real browser page, extension loading, or browser APIs that the fake fixture does not model.

For commands and test locations, see the [agent testing guide](../agents/testing.md). For context ownership and message paths, see [the architecture overview](../../ARCHITECTURE.md).
