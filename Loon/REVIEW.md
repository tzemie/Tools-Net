# Loon Custom Rules and Local Rewrite Review

Review date: 2026-09-15. The audit inspected repository files only; it did not confirm which configuration the phone actually loaded, edit Loon configurations, or execute their scripts.

## Files and Active Declarations

| File | Local Rule | Local Rewrite | Local Script | Plugin |
| --- | --- | --- | --- | --- |
| `Config/tzemie.lcf`, baseline for this review | 11 entries | 0 entries | 0 entries | 36 enabled, 4 disabled |
| `Config_kelee.conf`, reference configuration | 12 entries | 0 entries | 0 entries | 25 enabled, 4 disabled |
| `LOON_sooyaaabo`, reference configuration | 9 entries | 0 entries | 0 entries | 75 enabled, 8 disabled |

The `[Remote Script]` section in `LOON_sooyaaabo` is also empty. The directory originally contained five files when reviewed, with no separate local rewrite, script, or plugin source files. Plugin counts describe enablement declarations in the files; they do not prove successful downloading, loading, or execution on a device.

Empty local rewrite sections do not imply that rewriting is absent at runtime. The [iRingo WeatherKit](https://github.com/NSRingo/WeatherKit/releases/latest/download/iRingo.WeatherKit.lpx) plugin enabled on line 129 of `tzemie.lcf` was retrieved for read-only inspection. It contains `[Rule]`, `[Script]`, and `[MITM]`, including three request-script and two response-script declarations. Other plugin bodies were not individually audited in full; different URLs may still provide overlapping functionality.

## Custom Rule Findings

1. `Rules/Direct.list` contains 22 entries and `Rules/Extra_Proxy.list` contains five. Neither file has exact duplicate entries, and the two lists share no identical entries.
2. Lines 81-83 of `tzemie.lcf` route `tailscale.com`, `ts.net`, and `tailscale.io` through the main proxy group, while lines 22-24 of `Direct.list` include them in the direct-routing set. Loon local rules take precedence; Clash keeps explicit proxy rules before the shared direct-routing set. Addresses in `100.64.0.0/10` use DIRECT.
3. The `podcasts.apple.com` entry on line 1 of `Extra_Proxy.list` previously followed the main proxy group. Under the latest requirement, Apple rules precede shared sets in Clash, so Podcasts and other Apple services use `APPLE`. Shared rule entries remain unchanged, and Loon routing behavior remains as before.
4. `DOMAIN-SUFFIX,bookkeeper.itunes` on line 79 of `tzemie.lcf` does not match `bookkeeper.itunes.apple.com`. Clash has removed this local SG override; actual `*.apple.com` names are handled by the Apple set.
5. Line 112 of `tzemie.lcf` assigns DIRECT to the entire remote AppStore set. The Kelee resource could not be retrieved, so it has not been shown to contain download domains only. Clash has removed the previous DIRECT set for store entry points and uses exact-domain exceptions for two application-package CDNs instead.
6. Loon previously assigned Apple Intelligence and Apple Account to the US automatic group. Under the latest requirement, Clash places both under the selectable `APPLE` group.

Loon rule precedence reference: [Loon Rule documentation](https://nsloon.app/en/docs/Rule/).

## Rewrites, Plugins, and Migration Scope

- The baseline declares `Block_HTTPDNS`, `BlockAdvertisers`, and `Prevent_DNS_Leaks` enabled. Their names do not establish their complete behavior, and plugin URLs must not be imported as Mihomo routing-rule sets.
- The YouTube conversion plugin from `script.hub` is disabled, while a separate `YouTube_remove_ads.lpx` plugin is enabled. The former does not establish that all YouTube ad removal is disabled.
- The baseline also disables the WARP node-query, Cloudflare DNS, and TestFlightRegionUnlock plugins. No configuration contains an exact duplicate plugin URL; overlapping functionality has not been ruled out.
- This Mihomo update only optimizes routing. Loon request/response scripts, MITM, rewrites, and SSID conditions were not migrated to the router, and no new services were started for those features.
- Loon has not yet adopted the new policy of routing all Apple traffic through one proxy group with only application-download CDNs using DIRECT. Clash was implemented first as requested; see `../ClashForMihomo/README.md`.
