# UNKNOWN LOOTERS Host V9 — Python + Node.js Stability Pro

Python + Node.js Telegram hosting manager with premium admin controls, recovery tooling, backups and diagnostics.

## V9 highlights

- Python (`.py` / `.zip`) **and** Node.js (`.js` / `.zip` with `package.json` or entry `.js`) hosting.
- Automatic dependency install:
  - Python → private `.venv` + `pip install -r requirements.txt`
  - Node.js → `npm install` (or `npm ci` when lockfile present)
- SQLite snapshot/migration database (`elevatex_v9.db`) alongside backward-compatible JSON state.
- Internal watchdog with configurable interval and crash-loop protection.
- Scheduled project restarts and startup recovery.
- Per-user storage quotas with upload enforcement.
- Project backup, admin backup listing and confirmation-gated restore.
- Automatic log rotation, log size and log clear tools.
- Common-error diagnostics for project logs.
- Project dependency/compatibility tools: `/requirements`, `/piplist`, `/checkcompat`, `/repairenv`.
- Delegated read-only admin roles while destructive actions stay owner-only.
- Redeem-code manager: list, info, disable/enable and delete.
- Analytics dashboard.
- Runtime force-join toggle and brand/footer controls.
- Admin panel visit reminder every 72 hours by default. Use `/panelvisited` after manually visiting the hosting panel.
- External URL keep-alive remains available for optional health checks but is OFF by default.

## Supported project types

| Type     | Upload          | Entry detection                          | Dependencies              |
|----------|-----------------|------------------------------------------|---------------------------|
| Python   | `.py` or `.zip` | `main.py`, `bot.py`, `app.py`, …         | `requirements.txt` → pip  |
| Node.js  | `.js` or `.zip` | `index.js`, `main.js`, `package.json`, … | `package.json` → npm      |

**Note:** The host machine must have **Node.js + npm** installed for JS projects to run.

## New V9 commands

### Stability / projects
`/watchdog [on|off]`
`/setwatchdog SECONDS`
`/watchdogstatus`
`/schedulerestart PROJECT 6h|30m|1d`
`/scheduleremove PROJECT`
`/autostart PROJECT on|off`
`/diagnose PROJECT`
`/logsize PROJECT`
`/clearlogs PROJECT`
`/requirements PROJECT`
`/piplist PROJECT`
`/checkcompat PROJECT`
`/repairenv PROJECT`

### Storage / backup
`/storage`
`/setstorage USER_ID MB`
`/projectbackup PROJECT`
`/backups`
`/restorebackup FILENAME.zip CONFIRM`

### Admin / analytics
`/analytics`
`/addadmin USER_ID support|moderator|superadmin`
`/deladmin USER_ID`
`/admins`
`/codes`
`/codeinfo CODE`
`/disablecode CODE`
`/deletecode CODE`
`/forcejoin on|off`
`/setbrand NAME`
`/setfooter TEXT`

### Panel reminder
`/panelreminder [on|off]`
`/panelvisited`

The reminder defaults to 72 hours. It only reminds the owner to manually visit the hosting panel; it does not automate third-party login.

## Deployment

Set at least:

```bash
BOT_TOKEN=your_new_bot_token
OWNER_ID=your_telegram_user_id
```

Install:

```bash
pip install -r requirements.txt
# Optional but required for JS projects:
# install Node.js 18+ and npm on the host
python main.py
```

For arbitrary user-uploaded code, run UNKNOWN LOOTERS Host inside an isolated container/VM. Static scanning and process monitoring are not a complete sandbox.
