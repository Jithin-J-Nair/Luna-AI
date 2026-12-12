# Security policy

## Reporting a vulnerability

Report privately with GitHub Security Advisories. Open the **Security** tab of this repository and choose **Report a vulnerability**:

https://github.com/Jithin-J-Nair/Luna-AI/security/advisories/new

Do that instead of a public issue, pull request, or discussion.

Describe the file you exercised (`luna_orchestrator.py`, `luna_hud.html`, or a helper script), the impact, and how to reproduce it. Omit secrets, credentials, and personal data.

There is no bug-bounty program and no published response window. The maintainer replies on the advisory.

## Scope

Reports about the code on `main` of this repository are in scope. Active development continues in [Luna-AI-v5](https://github.com/Jithin-J-Nair/Luna-AI-v5). File a report there when the issue exists only in that tree.

`luna_orchestrator.py` can open an allow-list of Windows applications, type into the focused window, and press keys when it hears those phrases. That path is intentional. A note that only restates those commands, with no unexpected impact, is a product question and belongs in a public issue.

`LUNA_OBSIDIAN_API_KEY` is an environment variable. A committed key is a vulnerability. Do not paste the key into the advisory.
