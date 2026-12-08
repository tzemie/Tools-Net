# Project Context

Updated: 2026-09-15

## Purpose and canonical source

- Repository: [tzemie/Tool](https://github.com/tzemie/Tool). Canonical shared branch: `main`.
- Maintain VPN client configurations, routing rules, utility scripts, and documentation suitable for public sharing.
- The local working directory maps directly to the repository root. Keep the specific machine path in the local environment.
- The repository is public. Private connection details and personal context do not belong in this document.

## File index

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Maintenance instructions; read before editing |
| `PROJECT_CONTEXT.md` | Confirmed decisions, implementation status, and next steps |
| `CHATGPT_PROJECT_INSTRUCTIONS.md` | Instructions that can be copied into the ChatGPT project |
| `Loon/` | Loon configurations and routing lists under `Rules/` |
| `Loon/REVIEW.md` | Review of custom rules, local rewrites, and remote plugin declarations |
| `ClashForMihomo/` | Router-oriented Mihomo configuration; policy mapping and verification limits are in its `README.md` |
| `Quantumultx/` | Quantumult X configurations |

## Confirmed decisions

- Use the existing `tzemie/Tool` repository to share rules, scripts, and discussion conclusions suitable for public access.
- Keep all maintained file documentation, comments, instructions, and locally defined display labels in English, including `AGENTS.md`. Preserve functional literals and external identifiers when translating them would change behavior.
- Preserve existing client directory names and public paths. Organize new tools by purpose.
- Keep maintenance conventions in `AGENTS.md`. ChatGPT project instructions should point to that source instead of maintaining a duplicate rule set.
- Record useful confirmed conclusions here after discussions and perform relevant checks when implementing changes locally.
- Synchronize through explicit reads, Git commits, and pushes. Compare and reconcile changes made on both sides before publishing.

## Setup status and verification limits

- The repository was verified to exist, with `main` as its default branch and public visibility.
- Initial setup retrieved the repository's eight existing files and connected the local working directory to `origin/main`.
- Maintenance instructions, project context, ChatGPT project instruction text, and Git ignore rules are present.
- Initial repository setup preserved existing configuration and rule contents; that setup alone did not establish connectivity, client compatibility, or the absence of sensitive content.
- The current remote version is determined by the last successful push. This file does not prove that the ChatGPT project is connected or configured.
- This workflow does not provide background real-time synchronization or automatically convert chats into repository files.

## Workflow

1. Read `AGENTS.md`, this file, and the relevant configurations; identify the branch and version in use.
2. Separate confirmed requirements from unresolved recommendations. Only public-safe information belongs in the repository.
3. Implement changes locally, run appropriate checks, and update implementation and verification status.
4. Review the diff and selected files, commit and push when appropriate, and check that the remote commit matches.
5. ChatGPT should reread the repository for later work. Update uploaded copies separately.

## Open tasks

- Configure repository instructions in the target ChatGPT project and verify access by actually reading the files from that project.
- Continue maintaining individual client configurations and tools as requested.

## 2026-09-15: Loon and router Mihomo routing

- Other services use Loon's usual proxy direction as a baseline. Apple routing follows the user's newer Mihomo-specific requirement. The Loon routing behavior remains the reference as reviewed; see `ClashForMihomo/README.md` for groups and sources.
- Recognized Apple traffic uses the configurable `APPLE` group, initially US automatic, with regional and manual node choices and no DIRECT option. Exact hosts `iosapps.itunes.apple.com` and `osxapps.itunes.apple.com` use DIRECT for app-package delivery. Accounts, store pages, iCloud, Siri/Intelligence, Podcasts, system updates, and other recognized Apple services follow APPLE.
- Domain routing cannot perfectly separate all content on shared CDNs or cover every future download host. The exception does not make all iTunes, mzstatic, or system-update traffic direct.
- AI defaults to manual Singapore selection; TikTok, Netflix, Disney, and unmatched traffic default to Singapore automatic; GitHub, Google, and OneDrive follow the main proxy selector; Speedtest defaults to Hong Kong automatic.
- Both clients reuse the repository's existing custom proxy and direct lists. Mihomo retains NAS policies, advertising rules, other categories, and router integration settings. Phone-specific SSID, MITM, and plugin behavior is not migrated.
- The Mihomo configuration has 46 groups, 68 rules, and 39 providers. Mihomo v1.19.31 syntax validation passed. Verified rule resources passed 67 representative static cases and checks of 1,814 distinct Apple list entries. The configuration has not been deployed to the router or verified with live connections.
- All three Loon configurations have empty local Rewrite and Script sections. The analysis baseline, `tzemie.lcf`, declares 36 enabled remote plugins; empty local sections do not imply an absence of runtime rewriting. See `Loon/REVIEW.md`. No plugins were executed.
- Kelee sources returned HTTP 403 in the review environment. Other service categories use accessible rule sources, without a claim that both clients' domain coverage is identical. Saved selections and node subscriptions are outside this routing alignment.
- The subsequent English-language pass covers repository prose and local display identifiers. It does not authorize new routing changes, plugin execution, or credential publication.
- This describes local implementation. Public availability depends on a successful push after the relevant content checks.

## Future conclusion entries

For each entry, record the date, issue, confirmed decision, implementation status, verification, and remaining work. Do not paste complete chats or private connection details.
