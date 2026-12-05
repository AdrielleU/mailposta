# Data classification and flow (rules 4.1–4.7)

Reviewed: 2026-12-05

| Data | Class | Comes from | Stored in | Who can access (15.3) | Retention (21.4) |
|---|---|---|---|---|---|
| Email messages and attachments | PII / confidential (work mail is the employer's) | IMAP accounts | `data/mail/<account>/` Maildir (host bind mount) | the machine's single user; Claude Code when asked | `RETENTION_DAYS` (default 60), pruned each run |
| Search index and tags | PII (derived) | notmuch, tag rules | `data/index/` | the machine's user | rebuilt from the mirror |
| Drafts | PII | Claude Code / user | provider's Drafts folder, then synced down | the user | user deletes |
| Gmail app passwords | confidential | user | `.env` (plain text, chmod 600) | the machine's user | until revoked |
| Outlook refresh tokens | confidential | Microsoft sign-in | `credentials/oauth/` | the machine's user | until signed out / expired |
| Sync logs, run reports, audit log | internal (contains senders/subjects in commands) | the app | `data/logs/` | the machine's user | `LOG_RETENTION_DAYS` (default 30) |
| Web UI login hash | confidential | `bin/setup` | `.env` (bcrypt) | the machine's user | until changed |

## Encryption per data store (rules 14.1–14.12)
| Store | At rest | In transit | In backup | Keys held by |
|---|---|---|---|---|
| `data/` (mail, index, logs) | not encrypted by the app; full-disk encryption required by README — unconfirmed per machine | local only | user's own backups — unconfirmed; README says keep out of cloud-synced folders | the user |
| `.env`, `credentials/` | plain text files; full-disk encryption required by README | local only | same as above | the user |
| Sync ↔ mail providers | — | IMAP over TLS, HTTPS OAuth | — | provider certificates |
| Browser ↔ web UI | — | plain HTTP on 127.0.0.1 only (basic auth) | — | — |

## Third-party services that receive data (rules 20.2, 20.3)
| Service | Data it receives | Agreement (SOC 2 report / BAA / DPA) |
|---|---|---|
| Gmail / Google | IMAP login; drafts saved to the server | user's own account terms |
| Microsoft 365 / Outlook | OAuth sign-in, IMAP; drafts | user's own or employer's account terms |
| Anthropic (Claude Code) | email text the user asks Claude to read, search or draft | user's Claude terms — unconfirmed for work mail; check employer policy |
| GitHub Container Registry | the image only (no data, no secrets) | — |

Classes: public · internal · confidential · PHI/PII.

## Rules for this project
- Test data is synthetic; example rules in `examples/rules/` hold no real addresses.
- Files of these types never enter git or images: csv, xls*, pdf, db, sqlite, zip, logs, Maildir, `credentials/` (.gitignore, .dockerignore). `.gitignore` excludes `data/` and `credentials/` but does not list the file types yet (4.4).
