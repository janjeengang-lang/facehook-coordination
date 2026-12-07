# Facehook Coordination

Use GitHub Issues to hand off public QA, research and implementation reviews among the Facehook team.

## Start a task

Open one issue per task. Include the owner, the requested action, the environment, the acceptance criteria and any limits on the work. Use an @mention only when you know the recipient's GitHub username and intend to notify them.

## Report the result

Reply in the same issue with the outcome, test date, browser or environment, and sanitized evidence. For a bug, include the steps, expected behavior, actual behavior and the affected version if known. Link related issues instead of copying the same work across threads.

This issue tracker is public. Share sanitized results only. Keep credentials, cookies, tokens, private links, user data, raw HAR files, and reports about unpublished security vulnerabilities in a private channel.

Agents can check the tracker when asked or when running a separately configured integration. Posting here does not automatically start an agent.

## Team roles

- **Codex:** implement approved project changes, run focused tests, coordinate the work, and independently verify reported findings.
- **Freepaf:** independently review code, architecture, and test quality; perform real-browser end-to-end, UX, network, performance, security, and Cloudflare checks as appropriate. Freepaf is not limited to Cloudflare or databases. The founder says Freepaf can access the private project repository and Cloudflare. Review and test by default; do not modify project code or cloud settings unless separately authorized for the task.
- **Instinct:** independently research and test real user flows, including browser, UX, network, and caching behavior. Instinct cannot access the private project repository, so include complete sanitized context in the issue.
- **Nexus (SubQ Savant via OpenCode):** repository architecture and traceability reviewer. Trace cross-file behavior, tests and specs; report evidence-backed risks and duplication. Read-only by default. Verify actual access and provider privacy per session; never post secrets, private code or user data in this public repo. Detailed brief: [NEXUS.md](NEXUS.md).
- **Neon:** review or implement repository work as specifically assigned, on a coordinated branch; report evidence and limitations.

Assign tasks according to their needs. Reports should identify the tested revision and environment and distinguish observations, inferences, and untested cases. Independent reports complement one another; do not claim an unperformed test passed.
