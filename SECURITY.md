# Security policy

Imperium runs game servers on machines people care about, and the daemon runs as root. We take security reports seriously and we're grateful for them.

## Reporting a problem

Please don't open a public issue, pull request or Discord thread for a security problem.

Report it privately instead, in one of these ways:

- **GitHub private vulnerability reporting.** Open the repository on GitHub, go to the Security tab and choose "Report a vulnerability". This is the best way, because we can work on the fix together in a private advisory.
- **Email** [security@imperiumpanel.com](mailto:security@imperiumpanel.com).

Tell us as much as you can:

- which repository and version or commit you tested
- what the problem is and what an attacker could do with it
- steps to reproduce it, or a proof of concept
- anything you think would help us fix it

If you're not sure whether something is a security problem, report it privately anyway. We'd rather hear about it.

## What's in scope

- [imperiumhq/panel](https://github.com/imperiumhq/panel): the web panel
- [imperiumhq/api](https://github.com/imperiumhq/api): the panel backend, including the Enterprise code in `ee/`
- [imperiumhq/daemon](https://github.com/imperiumhq/daemon): `imperiumd`, the agent on each node
- the official installer and release artifacts

Examples of what we want to hear about:

- getting into another user's server, files, backups or account
- getting past a permission check, an admin role or API key scopes
- escaping a game server container, or making the daemon act outside its permitted directories or capability list
- authentication or session problems, including two-factor, passkeys, single sign-on and password resets
- secrets showing up in logs, error reports, API responses or the browser
- remote code execution, SQL injection, cross-site scripting, request forgery or server-side request forgery

## What's out of scope

- problems in a game server itself, or in a plugin, mod or template someone installed
- a server you run yourself that is misconfigured (for example an exposed database you set up)
- denial of service by flooding a server with traffic
- reports from automated scanners without a working example
- missing security headers or best practices with no real way to abuse them
- social engineering of maintainers or community members
- imperiumpanel.com and other websites we run, unless the problem lets you reach user data

## What happens next

These are goals, not promises. Imperium is a small project, and we'll tell you if we're running late.

- We aim to confirm we got your report within 3 days.
- We aim to tell you whether we can reproduce it, and how serious we think it is, within 7 days.
- We aim to ship a fix for serious problems within 30 days, and sooner for the worst ones.

We'll keep you updated while we work on it. Once a fix is out, we publish a GitHub security advisory and credit you by name, unless you'd rather stay anonymous.

## Supported versions

Imperium is in alpha and has no stable release yet. We fix security problems on the `main` branch of each repository. Once releases start, this page will say which versions get fixes.

## Safe harbour

If you act in good faith, stay within this policy, don't access or change other people's data beyond what you need to show the problem, and give us a reasonable time to fix it before you talk about it publicly, we won't take legal action against you.
