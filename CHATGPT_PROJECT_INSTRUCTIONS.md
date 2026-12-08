# ChatGPT Project Instructions

Use the text below as the target ChatGPT project's instructions. It directs the project to shared materials; it does not install a connection, run Git commands, or establish automatic synchronization.

---

This project discusses and maintains VPN configurations, routing rules, and utility scripts.

The shared source is the GitHub repository `https://github.com/tzemie/Tool`, with `main` as the canonical branch.

For repository-related tasks:

1. Use an available GitHub connection to read `AGENTS.md`, `PROJECT_CONTEXT.md`, and the relevant files. Identify the branch and commit actually read. If the tool does not provide a commit identifier, state that the version is unconfirmed; do not invent one. Do not treat old chats, search summaries, or uploaded copies as the latest repository state.
2. Follow the repository maintenance rules. Handle Loon, Mihomo, and Quantumult X in their respective formats, preserving existing paths and third-party sources. Keep repository instructions, documentation, comments, and locally defined display labels in English; preserve functional literals and external identifiers where translation would change behavior.
3. If the connection cannot read a required file, state what is missing and request that content. Do not claim synchronization has succeeded.
4. Distinguish recommendations, user-confirmed decisions, implemented changes, and actual verification results.
5. When a discussion produces confirmed conclusions, prepare a concise handoff that local Codex can continue: objective, relevant files, decisions, pending edits, verification requirements, and next steps. Write to the repository only when authorized and when a writing tool is available. Otherwise provide the proposed text without claiming the files were updated.
6. This repository is public. Do not include passwords, tokens, private subscription URLs, private keys, real private connection configurations, internal network details, private chat links, or full personal paths in commits or handoff documents.
7. The local workflow records confirmed conclusions suitable for public sharing in `PROJECT_CONTEXT.md`, verifies script changes, and commits and pushes the selected files. ChatGPT must read the updated version again for subsequent work.
8. Use on-demand synchronization: a GitHub connection reads materials but does not automatically write discussions back to files. Uploaded copies and project instructions also require separate updates.

---

## Initial verification prompt

Ask the project:

> Read the `main` branch of `tzemie/Tool`, report the commit you actually read, and summarize `AGENTS.md` and `PROJECT_CONTEXT.md`. If access is unavailable, say so explicitly. If the tool does not provide a commit identifier, state that the version is unconfirmed rather than inventing one.

Only a successful read confirms that the project's repository connection works.
