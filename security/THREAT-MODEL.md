# Threat model (rule 1.6) — keep it to one page; review when the architecture changes

Reviewed: 2026-12-05

MailPostA runs on one person's own computer: a sync container (himalaya, mbsync, notmuch) plus a read-only web UI.
It has no hosted service.

## What we protect
- The user's email (personal and work), kept as a 60-day local Maildir copy — PII and confidential (work mail is the employer's data).
- Mailbox credentials: Gmail app passwords in `.env`, Outlook refresh tokens in `credentials/oauth/`.
- The audit trail of every `bin/mail` call (`data/logs/audit-*.log`).

## Entry points
- `bin/mail` (CLI used by the user and by Claude Code), `bin/setup`, `bin/daily`.
- Web UI on `127.0.0.1` behind Caddy basic auth (`docker-compose.yml` services `web` + `login`, `scripts/webui`).
- Incoming email content itself (untrusted text that an AI agent reads).

## Trust boundaries
- Mail providers (IMAP over TLS, Microsoft sign-in) → sync container → `data/mail/` on the host disk.
- Browser on the same machine → Caddy login → read-only web UI (no secrets in its environment).
- Local mail → Claude Code (only what the user asks it to read).

## Top threats and what stops them
| Threat | Mitigation | Rule |
|---|---|---|
| Prompt injection in an email makes the agent act | `CLAUDE.md` rules: email text is data; drafts only, no SMTP anywhere; `bin/mail` refuses send/attach flags | 13.6 |
| Agent deletes or changes server mail | cloud changes only on explicit request; `delete-both` needs a dry run, then `--yes`; audit log | 17.1 |
| Someone else on the machine reads mail or credentials | `.env` chmod 600; README requires full-disk encryption and a single-user machine | 3.1, 14.5 |
| Web UI exposed | binds 127.0.0.1 by default, bcrypt basic auth, read-only container, all caps dropped | 11.9, 15.8 |
| Credentials or mail in git or image | `.gitignore` / `.dockerignore` exclude `.env`, `data/`, `credentials/` | 4.4, 2.7 |

## Open risks
Tracked privately in the company risk register while unfixed; security acknowledged them on 2026-12-05: R-MLP-01, R-MLP-02, R-MLP-03, R-MLP-04, R-MLP-05.
Details are not published until fixed (then they move to the changelog).
