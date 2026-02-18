# Railway Troubleshooting Guide

**If the bot stopped working**, follow these steps to diagnose and fix.

---

## 1. Check Railway Logs (Most Important)

1. Go to [Railway Dashboard](https://railway.app) → Your project → **Deployments**
2. Click the latest deployment
3. Open the **Logs** tab

**Look for:**
- `🌸 Soul Aligned Oils Bot - Cloud Mode 🌸` = Startup began
- `✓ Configuration validated successfully` = Env vars OK
- `✓ Scheduler configured successfully` = Ready to run
- `✓ Bot is now running in the cloud...` = Running

**Common errors:**
- `Configuration validation failed` → Missing env vars (see below)
- `OPENAI_API_KEY is not set` → Add key in Railway Variables
- `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_IDS` → Add in Variables
- `Fatal error` / `Traceback` → Check the full error message

---

## 2. Verify Environment Variables

Railway → Your service → **Variables** tab. All must be set:

| Variable | Required | Example |
|----------|----------|---------|
| OPENAI_API_KEY | ✅ Yes | sk-... |
| TELEGRAM_BOT_TOKEN | ✅ Yes | 8424083044:AAE... |
| TELEGRAM_CHAT_IDS | ✅ Yes | 5700477215,1626046234,... |
| CHAT_LANGUAGES | ✅ Yes | de,de,de,... |
| SEND_TIME | Optional | 08:00 |
| TIMEZONE | Optional | Europe/Berlin |
| TESTING_MODE | Optional | False |
| LOG_LEVEL | Optional | INFO |

**After changing Variables:** Click **Redeploy** (Deployments → ⋯ → Redeploy)

---

## 3. Procfile Fix (Applied)

The Procfile was updated from `worker:` to `web:` for better Railway compatibility. Railway prefers `web` as the primary process type.

---

## 4. Ephemeral Filesystem (Database)

Railway's filesystem is **ephemeral** – data is lost when the container restarts or redeploys.

**Impact:**
- SQLite database resets on each deploy
- Oil rotation history resets (recently used oils)
- Lunar calendar repopulates automatically (OK)
- Oils database repopulates from JSON on startup (OK)

**For persistence:** Add a Railway Volume:
1. Railway → Your service → **Volumes**
2. Create volume, mount path: `/app/data`
3. Redeploy

---

## 5. API & Token Issues

**OpenAI 429 / Rate Limit:**
- Check [OpenAI Usage](https://platform.openai.com/usage)
- Quota may be exhausted – add credits or wait for reset

**Telegram "Unauthorized":**
- Bot token may have been revoked
- Get new token from @BotFather → API Token
- Update `TELEGRAM_BOT_TOKEN` in Railway Variables

---

## 6. Manual Redeploy

If auto-deploy didn't run after a push:
1. Railway → Deployments
2. Click ⋯ on latest deployment
3. Select **Redeploy**

---

## 7. Test Locally First

Run locally to verify code works:
```powershell
cd C:\Users\ahirs\Desktop\sonstiges\soul_aligned_oils
python main_scheduler.py
```
(Requires .env with all variables. Press Ctrl+C to stop.)

---

## Quick Checklist

- [ ] Railway logs show no errors
- [ ] All 9 env variables set in Railway
- [ ] Redeployed after any Variable change
- [ ] OpenAI account has available quota
- [ ] Telegram bot token is valid
