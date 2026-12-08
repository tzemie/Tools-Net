# VPN Configuration, Rules, and Tool Maintenance

## 1. Purpose and language

- This directory corresponds to the `tzemie/Tool` GitHub repository and contains VPN configurations, routing rules, utility scripts, and documentation suitable for public sharing.
- Existing client directories are `Loon/`, `ClashForMihomo/`, and `Quantumultx/`. Preserve their spelling, file paths, and client subscription URLs.
- Keep all repository documentation, instructions, comments, and locally defined display labels in English, including this `AGENTS.md`. Apply this requirement to future additions and edits.
- Preserve functional data such as node-matching expressions, actual SSIDs, domain names, external identifiers, URLs, and credentials. Do not translate a literal if doing so changes behavior. Any alternate encoding must preserve its parsed value and be valid for the target client.
- When renaming a local policy or display identifier into English, update every dependent reference in the same configuration and check for collisions.
- Follow the target client's syntax and behavior. Windows and PowerShell conventions apply only to the relevant tools, not to every client configuration.
- Choose VPN protocols, servers, and new tools for the specific task; do not assume an implementation in advance.
- Keep changes focused on the requested tool or issue and preserve existing scripts, configurations, and user edits.

## 2. File organization

- Organize files by tool or independent purpose using short, recognizable directory names.
- A small tool may keep its script and `README.md` together. Add `scripts/`, `config-examples/`, or `tests/` only when complexity justifies them.
- Extract shared logic only when multiple consumers need it. Avoid frameworks or duplicate copies for simple scripts.
- Use descriptive file names such as `Test-VpnConnection.ps1`, rather than ambiguous names such as `FinalVersion2`.
- Preserve upstream sources and attribution when referencing or changing third-party configurations and rules. Check references before changing an existing public path.
- Keep downloaded client installers, runtime caches, and temporary diagnostic output outside this repository by default.

## 3. OneDrive and sensitive information

- This is a public repository. Treat committed content as readable by anyone. A local copy inside OneDrive also falls within that service's device synchronization scope.
- Do not place passwords, tokens, private keys, subscription URLs containing credentials or private connection details, recovery codes, or real private connection configurations in scripts, documentation, or examples.
- Prefer the client's credential store, Windows Credential Manager, or local configuration outside synchronized directories. Scripts should store only the reference mechanism.
- Store credentials, machine-specific state, configuration backups, and runtime logs under `%LOCALAPPDATA%\VPN-Tools\<tool>\` by default, and record the actual location locally.
- If the user explicitly requests synchronization of real configurations, explain the sensitive contents of the specific files and the synchronization scope, then act within the authorized scope.
- Redact logs and errors. Do not print complete tokens, private keys, private subscription URLs, or unscreened configuration bodies.
- Git ignore rules are an additional safeguard. They do not prevent OneDrive synchronization or replace the storage rules above.
- Public documentation must not contain private project or chat links, full personal workspace paths, device identities, internal network topology, or raw diagnostic logs. Record only the necessary technical conclusions.

## 4. Script and configuration changes

- Before editing a client configuration, identify its format, sections, policy groups, and references. Check compatibility item by item when migrating between clients.
- Document the PowerShell version, dependencies, and administrator requirements for Windows tools. Do not assume all devices have the same environment.
- Use `$PSScriptRoot`, parameters, or explicit user configuration for paths. Avoid hardcoded usernames, drive letters, and interface names.
- Prefer native PowerShell file operations with `-LiteralPath`, including for paths containing spaces or non-English characters.
- Do not overwrite `$HOME`, `$CODEX_HOME`, or system variables, and do not construct executable commands from unvalidated input.
- Check dependencies and target existence before execution. Inspect external command exit codes and report specific failure reasons.
- Bound network requests and retries. Success and failure must have recognizable output and exit codes.
- Scripts that change system configuration should be repeatable without creating duplicate rules and should support previews, such as `-WhatIf` when applicable.
- Request administrator access only for operations that need it. Do not change the global Execution Policy or disable security software without authorization.

## 5. Network changes and rollback

- Inspect the current state before applying a fix. Distinguish VPN connectivity, DNS, routing, system proxy, and target-service failures.
- Before changing DNS, routes, proxies, firewalls, interfaces, services, or startup behavior, describe the specific target, expected impact, and rollback method.
- Back up only the state needed for the current change and record the time and location. Handle sensitive backups according to section 3.
- Continue work already authorized by the user without repeated confirmation. A request to organize rules, assess configurations, or edit scripts does not authorize live network changes.
- If the next step exceeds the authorized scope or would interrupt an active remote connection without prior authorization, prepare the specific change and recovery plan before asking the user.
- Rollback must target the current change and avoid overwriting later user edits. Explain any recovery steps that cannot be automated before proceeding.
- Do not default to global network resets, bulk process termination, client removal, or deletion of historical configurations.

## 6. Verification

- Choose verification appropriate to the change: documentation review, syntax checks, parameter validation, preview, or execution. Do not create a test project for a simple documentation edit.
- When automated tests are warranted, check meaningful behavior, especially failure handling, repeated execution, and configuration recovery.
- Passing a static check proves only that check. It does not establish VPN connectivity or confirm that an issue is fixed.
- For live connectivity tests, use targets specified by the user or directly relevant to the task, and record the checks, time, and results.
- State what was verified and why anything remains unverified. A screenshot, log, or configuration file alone does not prove successful behavior.

## 7. Documentation and delivery

- Each usable tool's `README.md` should explain its purpose, environment, commands, main parameters, system effects, and applicable rollback steps.
- Use placeholders or redacted data in examples. Refer to Windows interface controls using their English labels.
- Summarize what changed, where the files are, how to use them, verification results, and remaining limitations.
- If the output is only documentation or a draft, say that it has not been implemented or run. Do not present a plan as a working feature.

## 8. Ongoing maintenance

- Explicit user instructions for the current task take precedence over this file. Authorization remains valid throughout the task.
- Add concise rules in response to real needs. Put tool-specific conventions in that tool's documentation.
- Read relevant scripts and documentation before editing and prefer existing implementations. Before reorganizing historical files, identify the targets, conflicts, and recovery method.

## 9. GitHub and ChatGPT consistency

- The repository's `main` branch is the canonical shared version. A local commit reaches GitHub only after a successful push.
- At the start of work, read this file and `PROJECT_CONTEXT.md`, and inspect local edits, the branch, and the remote version. Compare and reconcile divergence; never silently overwrite changes or force-push.
- Record confirmed conclusions suitable for public sharing in `PROJECT_CONTEXT.md`, distinguishing decisions, recommendations, implementation, and verification.
- Review the diff and stage files explicitly. Do not include caches, private configurations, or unrelated local files in a commit.
- The ChatGPT project should read the files needed for the current task through an available GitHub tool and identify the branch and commit actually read. If the tool does not provide a commit identifier, state that the version is unconfirmed; do not invent one. If access is unavailable, request the specific missing contents rather than assuming the latest version is available.
- Synchronization is on demand. Conversation conclusions are not automatically written to the repository, project instructions do not automatically follow repository edits, and uploaded copies require separate updates.
