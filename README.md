# 🤖 IG GC Bot

A high-quality Instagram Group Chat automation bot built with **Python, Flask, and `instagrapi`**. Designed with a **No-Ban Engine** to keep your account safe while automating welcomes, scheduled messages, and admin commands.

---

## ✨ Features

### 👋 Smart Welcome System
- Automatically welcomes any member when they send a message in the GC.
- **24-Hour Cooldown**: Each user is welcomed only once every 24 hours (configurable).
- **Randomized Templates**: 6+ different welcome variations, so every welcome feels fresh.
- **Mention Support**: Mentions the user with `@username`.
- **No Swipe Reply**: Sends as a normal message so it looks natural.
- **Random Emojis**: Picks 2 random emojis from a custom list every time.

**Example Welcomes:**



### ⏰ Scheduled Messages (IST Timezone)
Auto-sends fixed messages at specific times:

| Time | Message |
|------|---------|
| 07:00 AM | `GOOD MORNING @everyone UTH JAO AB SUBAH HO GYI` + random emoji |
| 11:11 AM | `11:11` + random heart emoji |
| 11:11 PM | `11:11` + random heart emoji |
| 11:59 PM | `GOOD NIGHT @everyone SOO JAO SAB KAL MILTE HAI` + random emoji |

### 🛡️ Admin DM Command — `/send_gc`
Admins can send messages to the GC **silently from the bot's DM**:

1. Open bot's DM (`@suspicious._bot`)
2. Send: `/send_gc Hello everyone!`
3. Bot will post `Hello everyone!` in the GC.
4. It looks like the bot sent it naturally — **no trace of the admin**.

Only usernames listed in `ADMINS` (inside `config.py`) can use this command.

### 📊 GC Commands

| Command | What it does |
|---------|--------------|
| `/daily` | Shows today's full report: Welcomes sent, total messages, active users, members added, members removed, total members |
| `/status` | Shows live GC status: total members, active today, messages today, welcomes, admin DMs |
| `/admin` | Replies with `GC ADMIN: EREN OR CHIRAG` |

### 🖥️ Live Dashboard
- Modern dark glassmorphism UI
- **Start / Stop** buttons (bot does NOT auto-start)
- Auto-updates every 3 seconds via `/api/stats`
- Live cards showing:
  - Total Welcomes
  - Admin DMs sent
  - Messages Today
  - Active Users Today
  - Members Added / Removed
  - Total Members
  - Last Activity timestamp
- **Error Box** appears in yellow if any error occurs (login fail, session expired, etc.)

### 🚀 No-Ban Engine
- **Human delays**: 2.5–6 seconds random wait before every send
- **Safe polling**: 5-second interval between GC checks
- **24-hour welcome cooldown**: prevents spam
- **Device fingerprint**: mobile device info set so Render's IP looks like a phone
- **Auto-stop on error**: if `login_required` or `467` detected, bot stops immediately to protect the account
- **No swipe replies**: all messages sent as normal, natural messages

---

## 📁 File Structure




---

## ⚙️ Configuration (`config.py`)

Edit `config.py` before deploying:

```python
BOT_USERNAME = "suspicious._bot"
GROUP_ID = "2961421587561271"

SESSION_ID = "YOUR_SESSION_ID"
CSRF_TOKEN = "YOUR_CSRF_TOKEN"
DS_USER_ID = "YOUR_DS_USER_ID"
IG_DID = "YOUR_IG_DID"

ADMINS = ["y0a1p", "eren"]

WELCOME_COOLDOWN = 86400   # 24 hours in seconds

WELCOME_TEMPLATES = [
    "WELCOME BACK TO OUR GC @{username} KESE HO AAP {emoji}",
    "HEYYY @{username} WELCOME BACK! KESE HO {emoji}",
    "AAGYE WAPAS @{username}? KESE HO AAP {emoji}",
    "WELCOME TO THE FAMILY @{username} KESE HO {emoji}",
    "BACK AGAIN @{username}? MISS KIYA TUMHE {emoji}",
    "HELLO @{username} WELCOME BACK TO GC {emoji}",
]

SCHEDULED = {
    "07:00": "GOOD MORNING @everyone UTH JAO AB SUBAH HO GYI {emoji}",
    "11:11": "11:11 {heart}",
    "23:11": "11:11 {heart}",
    "23:59": "GOOD NIGHT @everyone SOO JAO SAB KAL MILTE HAI {emoji}",
}