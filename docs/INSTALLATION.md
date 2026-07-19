# Installation and Setup

## Requirements

- Windows 10 or 11, 64-bit
- MetaTrader 5 installed for the target broker
- An `XAUUSD` or `GOLD` chart
- Internet only for Telegram, activation, cloud sync, or updates

No Python, compiler, database server, or administrator account is required for normal use.

## PC or VPS setup

1. Extract the Free ZIP to `%LOCALAPPDATA%\\SMC APEX CORE Free` or another writable directory.
2. Run `bin\\SMC_APEX_CORE_USER.exe` from that folder. Do not run it from inside the ZIP.
3. Select **MT5 Setup** and choose the detected terminal. If it is not listed, use the terminal's data folder path.
4. Select **Install or Repair EA**. The application copies the compiled EA to the selected terminal's `MQL5\\Experts` folder.
5. Restart MT5 or refresh Navigator. Open an `XAUUSD` or `GOLD` M1 chart.
6. Attach **SMC APEX CORE Visual Logger EA** from **Expert Advisors**.
7. Confirm the chart panel reports logger-only mode and real trading OFF.

## Optional configuration

- Telegram: add the bot token and chat ID in the User app. Credentials are stored by Windows Credential Manager, not in the EA.
- Cloud sync: redeem the issued device invite. Sync remains disabled until activation succeeds.
- Visuals: configure H1/H4 chart objects and the volume module through User Preferences.

## Data locations

The EA writes local logger data under the MT5/Common Files location. The Command Center configuration, logs, and cached update state are under `%LOCALAPPDATA%\\SMC APEX CORE`. Do not copy credentials between PCs.

