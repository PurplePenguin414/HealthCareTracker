# Security Policy

My Health stores personal health information (medications, appointments, period tracking, therapy notes, emergency info), so security reports are taken seriously, even though this is a small, single-maintainer project.

## Supported Versions

This project does not use numbered releases. Only the latest code on the `main` branch receives security fixes.

| Version                  | Supported          |
| ------------------------ | ------------------ |
| `main` (latest)          | :white_check_mark: |
| Older commits and forks  | :x:                |

If you self-host, run `git pull` and rebuild regularly to pick up fixes (see "Updating" in the README).

## Reporting a Vulnerability

**Please do not open a public issue or pull request for a security problem.**

Report it privately instead:

1. Go to the **Security** tab of this repository.
2. Click **Report a vulnerability** (GitHub private vulnerability reporting).

Please include:

- A description of the problem and its impact
- Steps to reproduce, or a proof of concept
- The commit or date of the version you tested
- Your deployment setup if it matters (Docker or not, reverse proxy, and so on)

**Never include real personal or health data in a report.** Use test data only.

### What to expect

This is maintained by one person in their spare time, so these are good-faith targets, not guarantees:

| Step                                   | Target                                      |
| -------------------------------------- | ------------------------------------------- |
| Acknowledgement of your report         | within 7 days                               |
| Initial assessment (accepted/declined) | within 14 days                              |
| Status updates while the fix is worked | about every 14 days                         |
| Fix for a confirmed issue              | as soon as practical, based on severity     |

- **If the report is accepted:** I will work on a fix, tell you when it is released, and credit you in the release notes or advisory if you want. Please keep the details private until a fix is available, and give me a reasonable chance to release it before you disclose publicly (90 days is a fair default).
- **If the report is declined:** I will explain why, for example if it is working as designed, needs an already-compromised server, or is out of scope.

## Scope

**In scope**

- Authentication or session bypass
- Access to health data without logging in
- Weaknesses in the Emergency Info share link or the API keys (`EMERGENCY_SHARE_KEY`, `WIDGET_API_KEY`, `APPT_API_KEY`)
- Injection (SQL, script/XSS, command), path traversal, or unsafe handling of uploaded appointment attachments
- Sensitive data exposed in logs, error messages or exports
- Vulnerable dependencies that are actually exploitable in this app

**Out of scope**

- Problems that require an attacker to already have access to your server, your `.env` file or your database
- Missing HTTPS or a weak password on a particular installation (see the checklist below)
- Denial of service through very high request volume, since there is no built-in rate limiting
- Findings from automated scanners without a demonstrated impact
- Social engineering, or physical access to someone's device

## Security design notes

- Single-user app with one shared password, stored only as a bcrypt hash in `.env`.
- Data is stored in a local SQLite file (`data/meds.db`) and an uploads folder. Nothing is sent to third parties unless you configure Discord webhooks.
- The Emergency Info share link and the API keys are bearer secrets: anyone who has them can read what that feature exposes. Treat them like passwords and rotate them by changing the value in `.env` and restarting.
- The Period and Therapy Notes tabs require login and are not exposed through the share link or the API keys.

## Hardening checklist for self-hosters

- Serve the app only over **HTTPS** and keep the container port bound to `127.0.0.1` behind a reverse proxy.
- Use a **strong, unique password** and a long random `SESSION_SECRET` (`openssl rand -hex 32`).
- Never commit `.env` or `data/` to git. Both are already in `.gitignore`.
- Leave `EMERGENCY_SHARE_KEY`, `WIDGET_API_KEY` and `APPT_API_KEY` blank unless you use those features.
- Add rate limiting or bot protection at your proxy or CDN if the site is reachable from the internet.
- Keep the host, Docker and this app **updated**, and **back up** `data/` and `.env`.
- Treat Discord webhook URLs as secrets. Reminders can contain medication and appointment names, so use a private channel.
