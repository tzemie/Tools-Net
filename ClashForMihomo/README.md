# Mihomo Router Configuration

Configuration: [Config/YYDS666_Pro (3).yaml](<Config/YYDS666_Pro (3).yaml>).

2026-09-15: Other services retain the previous alignment with Loon routing. Apple traffic now follows one selectable proxy group, with separate direct exceptions for app download CDNs. The original Loon configuration is preserved. This configuration uses Mihomo syntax and MRS rule sets; it cannot be used directly with the legacy Clash core.

## Service Routing

The table shows defaults when no selections have been saved. Manual node and policy selections in the two clients are not synchronized.

| Service | Mihomo Policy | Default Route |
| --- | --- | --- |
| Non-Apple traffic in the custom proxy list; three Tailscale domain suffixes | `FINAL-PROXY` | Hong Kong automatic; Hong Kong, Taiwan, Japan, Korea, Singapore, and US automatic groups are available |
| AI, including the existing Claude exceptions | `AI` → `SG-MANUAL` | Manually selected Singapore node; connections are rejected if no nodes match |
| TikTok / Netflix / Disney | Respective service group → `SG-AUTO` | Singapore automatic |
| Apple services: accounts, store pages, iCloud, Siri/Intelligence, Podcasts, system updates, and others | `APPLE` | US automatic by default; choose another region, follow the main proxy group, or select a node through `APPLE-MANUAL` |
| App download CDNs: `iosapps.itunes.apple.com`, `osxapps.itunes.apple.com` | `DIRECT` | Exact domain matches only |
| GitHub / Google / OneDrive | Respective service group → `FINAL-PROXY` | Follow the main proxy selection |
| Speedtest | `SPEEDTEST` → `HK-AUTO` | Hong Kong automatic; see the coverage limits below |
| Custom direct rules, LAN, and China rule sets | `DIRECT` or the existing `CN` | Direct |
| Unmatched traffic | `MATCH` → `SG-AUTO` | Singapore automatic, independent of the main proxy group |

Rule order: existing explicit bank/Tailscale rules → LAN → app download CDNs → Apple domains and address ranges → custom rule sets → existing Claude/NAS exceptions → ad blocking → other services and broad categories → final route. Apple takes precedence over ordinary custom proxy rules, advertising, AI, media, and China rule sets. GitHub precedes Dev, OneDrive precedes Microsoft, and Netflix/Disney precede Streaming.

## Apple Proxy Selection and Direct Downloads

- One `APPLE` service group replaces the previous `APPLE-AI` and `APPLE-ACCOUNT` groups. `APPLE` offers six regional automatic groups, `FINAL-PROXY`, and `APPLE-MANUAL`, with no DIRECT option. Both manual and automatic groups reject connections when they have no nodes.
- Recognized Apple traffic for accounts, App Store browsing/purchase APIs, iCloud, push notifications, Siri/Apple Intelligence, Apple Music/TV, Podcasts, system updates, and other services goes to `APPLE`. Matching Apple first also overrides Apple domains in the existing advertising lists. This priority implements the requirement to route all Apple traffic through the selected proxy.
- The download exceptions are two exact `DOMAIN` rules. They do not cover the entire `itunes.apple.com`, `apps.apple.com`, or `mzstatic.com` suffixes, or route all system updates, images, music, or general CDN suffixes directly.
- The two hosts are listed under the Apps classification in [Apple's content caching configuration](https://suconfig.apple.com/resource/registration/v1/config.plist). That classification also depends on request paths, while domain routing cannot see the full path inside HTTPS. This practical split therefore **cannot guarantee separation of every App Store download from shared content**. Add new distribution domains only when supported by actual rule-match records from the device; do not expand direct routing to shared CDN IP ranges.
- Apple's [alternative distribution package API](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-alternativedistributionpackagevariants-_id_) also uses `iosapps.itunes.apple.com`, so the direct exception may cover app packages from alternative marketplaces as well.
- Connections with a known real destination IP but no domain use Apple's published ranges `17.0.0.0/8`, `2403:300::/32`, `2620:149::/32`, and `2a01:b740::/32` to select `APPLE`, with `no-resolve`. When the download domain is available, its exception matches first. Without a domain, a shared IP cannot identify whether the connection is an app download. The IPv6 settings are unchanged.

See Apple's [enterprise network documentation](https://support.apple.com/en-us/101555) for shared app/media hosts, system update hosts, and address ranges. Selecting a proxy route does not prove service availability; actual device validation is still required.

The `tailscale.com`, `ts.net`, and `tailscale.io` entries in `Direct.list` conflict with Loon's local proxy rules. This configuration preserves Loon's local-rule precedence: those three suffixes match a proxy rule first, while `100.64.0.0/10` routes directly. The custom list files were not changed.

## Rule Sources and Alignment Limits

- Custom proxy and direct routing share the repository's existing `Loon/Rules/Extra_Proxy.list` and `Direct.list`, using Mihomo `classical` + `text`. This removes the previous duplicate Alibaba/Futu domain entries.
- Apple Intelligence retains the [original ddgksf2013 list](https://raw.githubusercontent.com/ddgksf2013/Filter/refs/heads/master/AppleIntelligence.list) used by Loon.
- TikTok, AI, Netflix, Disney, GitHub, Google, OneDrive, and Speedtest retain the Mihomo rules from the original configuration maintainer's [666OS/rules](https://github.com/666OS/rules/tree/release/mihomo) repository. The previously unused Netflix and Disney sets are now referenced.
- The separate `AppleID` and `AppStore` providers were removed. Accounts and store entry points now use the main Apple set, avoiding the previous direct routing of store pages that would conflict with the new requirement.
- Earlier requests to all 12 Kelee URLs in Loon returned HTTP 403, so their contents were not retrieved. Other services therefore remain an alignment of **service policies**; identical coverage of third-party rules has not been established. The current `Speedtest` set is also not equivalent to Loon's `SpeedtestInternational`.
- LAN and China traffic continue to use the router configuration's existing `Private` / `PrivateIP` and `China` / `ChinaIP` sets. Loon's LAN/REGION lists were not copied wholesale. Ad blocking and categories specific to the router configuration still affect the final match.

Mihomo matches rules in order. Rule-set contents must match their `behavior` and `format`: [routing rules](https://wiki.metacubex.one/config/rules/) and [rule providers](https://wiki.metacubex.one/config/rule-providers/).

## Router Integration

1. Use the existing router plugin to inject nodes/subscriptions, or configure `proxy-providers` in the device's private configuration. The node and subscription sections in this file are empty; importing it alone does not establish that it is usable.
2. Retain the device's existing traffic interception method and inspect the final configuration generated by the plugin. Existing ports, DNS, TUN, `allow-lan`, authentication, and controller settings were preserved. The router itself was not modified.
3. Select each service policy in the dashboard. For `AI`, choose a Singapore node in `SG-MANUAL`. For Apple, choose a region in `APPLE` or choose `APPLE-MANUAL` and then select a specific node. `profile.store-selected: true` retains existing selections that remain valid; it does not clear all saved manual selections.
4. Check rule-set updates, node availability, and actual rule matches, then validate each service. Automatic groups reject connections if no matching nodes are available for their region, such as Singapore or the US.

SSID switching, MITM certificates, plugins, rewrites, and scripts on the phone remain Loon's responsibility. Loon's direct-routing conditions for specific Wi-Fi networks are not copied to the router; its AI and FINAL routes already bypass the SSID wrappers. Router latency checks retain their existing 900-second interval; Loon's 60-second interval was not copied.

The direct bypass for `198.18.x.x` in Loon's local rules was not copied either. Mihomo currently uses this range for fake-IP allocation, so it must not be copied as an ordinary LAN range.

YAML Unicode escape sequences preserve the original matching of external node names without translating functional filter values.

## Validation and Maintenance

Validation results for this revision, 2026-09-15:

- The official Mihomo v1.19.31 core passed `-t`: 46 policy groups, 68 rules, and 39 providers, with complete references, no policy cycles, and no duplicate rules.
- All 39 providers reuse resources successfully retrieved and parsed by the native core in the previous revision. Cached hashes and URLs were rechecked; no unverified remote rule sources were added.
- All 67 representative static matching cases passed. They cover exact download matches, proxy routing for store/account/iCloud/system updates, Apple IPv4/IPv6 ranges, other retained routes, and match order when the destination IP is already known.
- Static matches for all 1,814 deduplicated entries in the Apple and Apple Intelligence lists met expectations. This validates the current lists and rule order; it does not prove coverage of every future Apple service.
- No group reachable from APPLE has a DIRECT/COMPATIBLE fallback; empty dynamic node groups use REJECT. Existing router DNS, TUN, ports, LAN, authentication, controller, sniffer, and profile settings match their state before this revision.

- See the [Loon review](../Loon/REVIEW.md) for custom-rule and local-rewrite findings, including empty local sections, enabled remote plugins, and existing rule conflicts. The Loon files were preserved unchanged.

These checks did not run a proxy service, resolve test domains, establish test connections, or operate the router. The router core version, plugin-generated configuration, node sources, saved manual selections, actual connectivity, and streaming access remain unverified.

For future public-domain additions or removals, update the shared custom lists first. After a successful Git push, refresh the rule sets in each client. Maintain third-party sources, policy selections, and client-specific settings separately.

Before publishing, check credentials and Git history as required by the repository's `AGENTS.md`. Keep private live configurations separate from public templates. Git ignore rules cannot remove sensitive content that has already been committed.
