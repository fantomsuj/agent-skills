---
name: "aside-extension-testing"
description: "Test a local or installed browser extension in Aside against a real website. Use when asked to load or reload an unpacked extension, exercise its in-page UI, investigate capture or integration bugs, or verify a browser extension change."
---

# Test browser extensions in Aside

Test the actual installed build and site, not just a mock. Treat the user's browser and account data as live. Use a harmless test conversation or fixture when the workflow requires new data, and identify any state left behind. Do not delete user data, change extension settings, or run imports, exports, or expensive actions just to test without authorization. Never expose private content or credentials in reports or screenshots.

## Establish the build and environment

1. Read the Aside Chrome skill and any relevant site skill. Inspect the repository's README, manifest, test commands, and git status, branch, and commit. Record dirty files without changing them. Compare the requested PR or branch with the local checkout; do not call a test of `main` a test of an unmerged PR. Use a separate worktree if a different build must be tested, and preserve the user's work.
2. Find existing target-site tabs before opening one. Inspect `chrome://extensions/` to confirm the extension is enabled, its version, ID, site access, and the unpacked source path. If it is already loaded from the requested directory, reload it to pick up local files. Reload or open a fresh target tab afterward: extension reloads do not reliably reinject content scripts into old tabs. Avoid discarding unsaved form data. Do not install a duplicate copy or reset its storage without a reason and authorization.
3. Note browser, viewport, target route, account state, build, and relevant feature settings. Distinguish an extension problem from a login, site permission, stale-tab, or browser-tool limitation. If the extension cannot load, inspect its extension details and errors and report the blocker.

## Exercise the live integration

- Use `snapshot(page)` first for page structure. Aside snapshots may omit extension UI inside shadow DOM. Before concluding that an interface failed to mount, inspect the manifest and its known host element; use Playwright locators that pierce an open shadow root, inspect that specific host, and use a screenshot for visual confirmation. Closed shadow roots may require a supported browser UI or coordinate fallback. Don't infer an extension failure from an empty accessibility snapshot alone.
- Locate entry points from the README or code: toolbar action, keyboard shortcut, in-page button, rail, or menu. Browser-managed shortcuts may not fire from synthetic page keyboard events or in a background tab. A failed synthetic shortcut alone does not prove a user-facing bug. Verify state changes after each action.
- Exercise the main flows relevant to the request, including navigation between pages, reload, open/close, search, settings, empty/error states, and persistence. Use small, clearly labeled test data when needed. For capture extensions, compare the live site's prompt and reply with the extension's history **and** saved/offline copy after streaming, waiting, navigation, and reload. Counts alone do not prove content was saved. Check for duplicates, missing replies, incorrect status, and stale views. Don't assume an unfinished import is broken or resume it without considering side effects.
- For audio or voice features, distinguish a displayed setting, a diagnostic request rewrite, actual transport/playback, and an audible speed change. Report only the levels verified. Do not claim you heard audio if you did not.
- Inspect the page visually, especially overlays and fixed controls. Test representative viewport sizes, sidebar/drawer states, and expanded/collapsed widgets. Check that extension UI does not cover native controls or intercept their clicks. Where helpful, compare bounding rectangles and hit targets, and capture a focused screenshot. A passing DOM test does not establish that the layout is usable.
- Run relevant existing automated tests where feasible. Clearly separate mock, code-inspection, and live-site findings. When a live result is unexpected, retry after a fresh snapshot and allow for asynchronous updates. Avoid treating a single stale view as a persistent data loss.

## Report and clean up

For each confirmed issue, give the build, site and conditions, reproducible steps, expected versus actual behavior, impact, and evidence. Label suspected causes and untested paths as such. Include what worked, test limitations, and any side effects or test data left behind. Use a focused, non-sensitive screenshot when it proves a visual issue. Close agent-owned temporary tabs when they are no longer needed; leave the user's original tabs and data intact. Do not silently change branches, installed extension storage, or account settings.
