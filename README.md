# Archived: SMC APEX CORE Free

This legacy repository is read-only. Free-trial and Paid users now use the same
**SMC APEX CORE User** application. Download the current User release from:

https://github.com/firyomaefx/SMC_APEX_CORE_RELEASES/releases/latest

Entitlement controls Trial and Paid access; users do not need separate apps.
Existing local settings and logger data are preserved during supported updates.

## Legacy Documentation

Version: `0.18.5`

SMC APEX CORE Free is the User Command Center for logger-only Gold/XAUUSD research. It installs and monitors the compiled MT5 EA, shows H4/H1 planning information, manages Telegram preferences, and can synchronize approved logger data after device activation.

## Trial and paid access

The same standalone User application supports both User access states. It does
not contain Owner controls.

| Access state | Duration | Available capabilities |
| --- | --- | --- |
| Trial User | 60 days from server activation | Local logger, MT5 EA repair, H1/H4 plans, Telegram, updates, and activated device sync. |
| Paid User | Active subscription term | Retains User capabilities after payment and receives the supported paid-user feature set. |
| Expired User | After trial or subscription expiry | Local logger and local data remain available; protected cloud and premium capabilities are read-only until renewal. |

Trial dates are anchored on the licensing service, not the Windows clock. A
licence permits up to two validated PC/VPS devices. Renewal preserves local
data and settings. Neither Trial User nor Paid User can access Owner APIs,
central customer data, model publishing, licensing administration, or owner
execution controls.

## Included

- `bin/SMC_APEX_CORE_USER.exe`
- `mt5/SMC_APEX_CORE_VISUAL_LOGGER_EA.ex5`
- Installation and recovery documentation

## Not included

- Owner dashboard and administration controls
- Model training, deployment, central-user views, or license issuance
- Source code, API keys, credentials, or proprietary scoring configuration
- Real trading execution

## Quick start

1. Extract the release ZIP to a writable folder.
2. Run `bin/SMC_APEX_CORE_USER.exe`.
3. In **MT5 Setup**, select the terminal and choose **Install or Repair EA**.
4. Restart MT5, open an `XAUUSD` or `GOLD` M1 chart, and attach **SMC APEX CORE Visual Logger EA**.
5. Enable the EA's logger consent and local database settings.
6. Activate the issued invite in **Trial & License** before enabling cloud sync.

Read [Installation](docs/INSTALLATION.md), [Troubleshooting](docs/TROUBLESHOOTING.md), and [Backup, migration, and rollback](docs/BACKUP_MIGRATION_ROLLBACK.md) before upgrading an existing PC or VPS.

## Important limits

This release is logger-only. It does not send, modify, or close broker orders. It is a research and data-collection tool, not investment advice or a profitability guarantee.

## Updates

Manual update is supported: download the next verified Free release, close the User Command Center, extract over the existing application folder, and reopen it. Your local databases and configuration are stored outside the release folder and are preserved. Automatic update discovery is only used when a separately configured, signed update channel is available.
