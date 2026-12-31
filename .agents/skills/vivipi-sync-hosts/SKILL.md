---
name: vivipi-sync-hosts
description: Sync the ViviPi Pico and the h Commodore health-check alias with current /etc/hosts addresses, deploy the updated config, and verify the OLED.
---

Work in the ViviPi checkout. Read its AGENTS.md for deployment and verification requirements.

- Confirm the alias with `bash -ic 'alias h'`. It normally invokes `scripts/c64_health_check`, whose Python runner loads the same preferred build profile used by `./build deploy`.
- Read active entries directly from /etc/hosts, ignoring comments and matching whole hostname fields. The local profile's `wifi.host_aliases.c64` maps to the /etc/hosts name `c64u`. The `u64` and `u2` names map directly. Surface conflicting active entries instead of guessing. For a host with a loopback hosts entry, verify its LAN address with `ip -4 -br addr` and use that for the Pico.
- Update the relevant aliases in `config/build-deploy.local.yaml` in place. Preserve other local settings and avoid displaying or copying credentials. The check targets in `config/checks.local.yaml` already refer to these aliases.
- Run the health-check wrapper and verify which IPs it used. A probe failure can coexist with a successful address update. Use `./build deploy --device <id>` to install the updated config on the intended named Pico in a multi-device profile, then verify the live health overview with a camera or equivalent hardware-facing observation per AGENTS.md. Verify the rendered aliases without dumping the credential-bearing config. Report any unfinished checks separately from deployment status.
