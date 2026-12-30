# plugin-email-unified-inbox

Replaces the [Gen Workspace](https://github.com/geniusdynamics/gen-workspace) Email left menu: views over all inboxes on top, then each inbox with its folders. Settings -> Plugins -> Unified inbox chooses the combined sections (all at first) and the inboxes (only the main one at first); other inboxes are not loaded in those views. Switch it off to get the normal menu back.

For builds that use the verified Workspace source lock, select `email-unified-inbox` in `mailflare.config.json` at the version in that build's lock. Example for a build that locks 1.0.2:

```json
{ "plugins": { "email-unified-inbox": "1.0.2" } }
```

The [Gen Workspace Extensions catalog](https://github.com/geniusdynamics/gen-workspace-extensions) lists the reviewed source commit. Older tag-based builds still use their configured release sources; these snapshots have no release tags.

This source uses the private, host-provided `@genius/workspace-plugin-sdk`. Build it with a Gen Workspace checkout that supports that name. Older hosts that only resolve `@mailflare/plugin-sdk` need a compatible earlier snapshot. The SDK is bundled with the host.

This plugin requires an Email app with the `mail.navigation` slot.
