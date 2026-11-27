# Changelog

## 0.2.1 (2026-11-26)

Its theme is set only from the platform's page (the security sweep of 2026-11-26). `theme` had no gate: the platform
hands an ask from any program on this machine to a hook, so one request set the theme of every Liminal app's page.
Now `PAGE_ONLY_HOOKS = ("theme",)`: another plugin's ask and an ask naming no one are refused in words, and the
platform asks its login whether you are at its page before it asks the hook (liminal-platform 0.34.0). `status` and
`present` stay reads anyone here may ask; the command line calls the method and is no ask. Tests: who is refused, and
that no hook of its own is left undeclared. Needs liminal-libs>=1.66.0 (who asks a hook).

## 0.2.0 (2026-11-11)

Its API on its page, plugin API 2.2 (the user: "each plugin should reflect the the API its attached to, and present
links that provide documentation, the plugin interface should more or less contain what it already has, BUT, it should
also expose more of what the API is about"). One card (`apis.py`): Liminal's own UI preferences, local only, linked to
the library's own pages on GitHub (pcxmac-dev/liminal-libs, public; the `release/0.2.0` branch): the UI preferences,
the frame's `GET /api/ui`, `theme.js`, `liminal.css`, the library's changes. Its parts the plugin uses (the theme, the
file, the themes' colours) first, then the rest; its calls (`ui.preferences`, `ui.save_preferences`,
`ui.preferences_file`) beside `GET /api/ui` and theme.js'. It keeps nothing between two reads: `api_facts()` stays the
contract's ({}). Tests: the card names the library calls the plugin makes; a link check runs with LIMINAL_VENDOR_PAGES=1.
Needs liminal-libs>=1.49.0.

## 0.1.0 (2026-11-07)

The first release: the UI's theme (Dark, Midnight, Graphite, Light, Paper) chosen on the platform for every
Liminal app's page, kept in the library's UI preferences (liminal-libs 1.23.0: the data folder's `ui.json`,
`GET /api/ui` on every app's frame, `theme.js`).
