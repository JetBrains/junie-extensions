---
name: revyl
description: Check mobile and web app changes on Revyl cloud iOS and Android devices and browsers through the Revyl MCP server. Use when asked to run an app on a device, verify a UI change, run a Revyl test, or look up an app's screens in Atlas.
---

# Revyl

Revyl provides cloud iOS simulators, Android emulators and browsers, AI end-to-end tests, and Atlas, a map of an app's screens and flows. Use the `Revyl` MCP server instead of local emulators when the user wants a cloud device or Revyl tests.

## When to Use

- Run or check an app build on an iOS or Android device
- Verify a UI change with screenshots as evidence
- Run an existing Revyl test and read its result
- Find which screens or flows a change touches (Atlas)

## How to Use

**Step 1 — Pick the app and build**: call `list_apps`, then `list_builds` for the app

**Step 2 — Start a device**: call `start_device_session` with the platform and build

**Step 3 — Drive and observe**: call `screenshot`, then `device_action` to tap, type or swipe; take a screenshot after each meaningful step

**Step 4 — Debug**: call `get_device_logs` and `get_network_requests` when something fails

**Step 5 — Tests and Atlas**: call `run_test` for an existing test; call `atlas_search` to find screens and flows

## Constraints

- MUST stop device sessions you started when the check is done
- MUST report what you saw with screenshots, not assumptions
- MUST NOT start a device session or run tests unless the user asked for a device check
