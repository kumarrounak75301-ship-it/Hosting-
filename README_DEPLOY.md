# UNKNOWN LOOTERS BOT

Developer: **UNKNOWN LOOTERS**

Telegram bot (python-telegram-bot) with Force Join status UI, referral access,
Firebase / JSON dual storage, checker + dashboard modules.

## Files

| File | Role |
|------|------|
| `unknown_looters_bot.py` | Main bot (modified from original VIP source) |
| `requirements.txt` | Python dependencies |
| This README | Firebase + Railway setup |

## Environment variables (Railway)

| Variable | Required | Description |
|----------|----------|-------------|
| `BOT_TOKEN` | **yes** | Telegram bot token from @BotFather |
| `FIREBASE_DB_URL` | for cloud storage | e.g. `https://YOUR-PROJECT-default-rtdb.firebaseio.com` |
| `FIREBASE_CREDENTIALS` | for cloud storage | Service-account JSON **string** (or path, or base64 of JSON) |
| `ADMINS_FILE` | optional | default `admins.json` |
| `OWNER_ID` | hardcoded in source | change in code if needed |

Never commit real tokens or service-account JSON.

## Firebase Realtime Database structure

```
bot/
  referrals/          # { "<uid>": { access_expires_at, referrals[], referred_by, ... } }
  admins/             # [ uid, uid, ... ]
  banned/             # [ uid, ... ]
  redeem_keys/        # { "VIP-XXXX-...": { hours, max_uses, used_by[], ... } }
  force_join_channels/# [ { id, label, url, request, private }, ... ]
  known_users/        # [ uid, ... ]
  maintenance/        # { enabled, features: { checker, otp, files, generate } }
  captcha/            # { enabled: true }
  global_firebases/   # [ { url, tag }, ... ]
```

Rules (console → Realtime Database → Rules) — tighten for production:

```json
{
  "rules": {
    "bot": {
      ".read": false,
      ".write": false
    }
  }
}
```

Admin SDK bypasses security rules; clients must not use the same credentials.

### Migration

On first start with valid Firebase env vars, `run_storage_migration()` copies
existing local JSON files into empty Firebase paths only (never overwrites
remote data that already exists). Local JSON continues as dual-write backup.

## Railway deployment

1. Create a new Railway project → **Empty service** or **GitHub deploy**.
2. Add environment variables listed above.
3. Set start command:
   ```
   python unknown_looters_bot.py
   ```
4. Root directory: wherever the bot file and `requirements.txt` live.
5. Railway detects Python from `requirements.txt` and installs deps.
6. Ensure the bot process is a **worker** (long-running), not a web service
   that expects HTTP on `$PORT` (unless you add a health endpoint yourself).

### Build / start commands

```
# install
pip install -r requirements.txt

# run
python unknown_looters_bot.py
```

Railway start command (Settings → Deploy):

```
python unknown_looters_bot.py
```

## Force Join UI

- Caption: **CHANNEL JOIN REQUIRED** + user first name + UNKNOWN LOOTERS branding.
- Each channel button shows **⏳ PENDING · JOIN/REQUEST** or **✅ JOINED**.
- **CHECK MEMBERSHIP** re-queries `getChatMember` for every required channel.
- Access unlocks only when all channels are verified (or join-request recorded
  for private request channels).
- Bot must be admin in each required channel/group.

Default channels in code are placeholders — set real ones via Admin Panel
→ Force Join Channels, or edit `DEFAULT_CHANNELS` / Firebase path
`bot/force_join_channels`.

## Branding

All user-facing strings use **UNKNOWN LOOTERS** / **Developer · UNKNOWN LOOTERS**.
Checker panel link host renamed to `unknownlooters.netlify.app` (update DNS
or change `generate_vercel_link` if you host a different panel).

## Security notes

- `BOT_TOKEN` and Firebase credentials only via environment variables.
- Do not log full tokens or service-account private keys.
- SMS bomber / OTP modules from the original source are preserved as-is
  (not enhanced). Restrict access via existing approval / key gates.

## Modified surface (summary)

1. Full rebrand → UNKNOWN LOOTERS
2. Force Join keyboard is status-aware (PENDING / JOINED per channel)
3. Force Join caption matches CHANNEL JOIN REQUIRED layout
4. Firebase Admin dual-write for referrals + admins (+ migration hook for related JSON)
5. requirements.txt + Railway / Firebase instructions
6. Syntax validated with `python -m py_compile`
