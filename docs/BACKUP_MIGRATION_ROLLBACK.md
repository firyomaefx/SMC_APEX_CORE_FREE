# Backup, Migration, and Rollback

## Backup before an update

1. Close MT5 and the User app.
2. In the User app, use the local database/CSV backup action when available.
3. Copy `%LOCALAPPDATA%\\SMC APEX CORE` and the MT5 Common Files logger database folder to a separate drive.
4. Never copy Windows Credential Manager secrets, device leases, or another device's configuration to a different PC.

## Migration

Extract the newer release over the existing application folder. Run it once so local database migrations complete. Restart MT5 and confirm the EA heartbeat and local logger status.

## Rollback

If the new app fails to start, close it, restore the previous application folder, and reopen it. Local database backups are backward-compatible only when noted in the release notes. Do not downgrade a database after a destructive schema migration without restoring its matching backup.

