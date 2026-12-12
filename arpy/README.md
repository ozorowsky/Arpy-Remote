# Arpy Remote

Arpy Remote is ArpCode's build of [RustDesk](https://github.com/rustdesk/rustdesk) (AGPL-3.0; this fork's
source is this repository). It is built in two flavors from the same source:

- `customer.json`: **Arpy Remote**, incoming-only. No tray icon, no outgoing "Control remote desktop",
  no connection window during a session (the ArpCode Support window is the person's control), password-only
  access, and only ArpCode's RustDesk server.
- `technician.json`: **Arpy Remote Tech**, outgoing-only, starts sessions in Scale adaptive and muted.

The app names are `ArpyRemote` and `ArpyRemoteTech` (no space): RustDesk's installer only accepts letters,
numbers, hyphens and underscores, because the name goes into its install scripts and paths.

The JSON uses RustDesk's custom-client format. Instead of a signed `custom.txt`, the build embeds it
(`ARPY_CLIENT_CONFIG`, read in `src/common.rs` `load_custom_client`). The server address and key are
public values: every client needs them to reach the server. No passwords or private keys belong here.

Builds: `.github/workflows/arpy-windows.yml`.
