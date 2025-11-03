# Uniqua
# 🔒 Discord Security Bot (Python)

A powerful all-in-one Discord security bot built with `discord.py`.  
This bot automatically **detects malicious links**, **scans for viruses**, **flags pornographic content**, and provides **anti-nuke protection**.  
It also DMs the server owner privately whenever it deletes or blocks suspicious activity.

---

## ✨ Features

✅ Malicious link detection (regex + blacklist + optional VirusTotal integration)  
✅ Attachment scanning (flags suspicious file types like `.exe`, `.bat`, `.jar`, etc.)  
✅ Porn/NSFW message and image detection (keyword and filename based, optional Google Vision integration)  
✅ Real-time **Anti-Nuke Protection** — detects mass bans/deletions and instantly disables attackers  
✅ Scheduled scans to re-check recent messages and attachments  
✅ Only DMs the **owner** when malicious activity is removed  
✅ Owner-only commands for control and diagnostics  
✅ Fully asynchronous, lightweight, and Pythonic  

---

```bash
git clone https://github.com/yourusername/discord-security-bot.git
cd discord-security-bot
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

