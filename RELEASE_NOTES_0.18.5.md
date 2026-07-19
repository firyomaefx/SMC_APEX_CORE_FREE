# SMC APEX CORE Free 0.18.5

Release date: 2026-07-20

## Included

- User-only Windows Command Center.
- Compiled MT5 Visual Logger EA for `XAUUSD` and `GOLD`.
- Local SQLite/CSV logging, device-activated five-minute sync, Telegram preferences, H1/H4 planning, and update checks.

## Safety

- Logger-only operation. It does not submit, change, or close broker orders.
- The package contains no API keys, license secrets, owner tokens, editable EA source, or central database access.

## Upgrade compatibility

- Close the User Command Center before replacing the application folder.
- Local configuration and databases are outside the release folder and are retained.
- Keep a backup before upgrading. See `docs/BACKUP_MIGRATION_ROLLBACK.md`.

## Known limitations

- Cloud sync requires a separately issued device invite and internet access.
- Automatic update installation is available only when a signed update channel is configured.
- MT5 must be restarted or refreshed after EA repair.
