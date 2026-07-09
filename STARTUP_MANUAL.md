# n8n Expense Reimbursement Bot - Startup Manual

**Total setup time:** ~5 minutes (once Tailscale is installed on both machines)

---

## Prerequisites

- Hetzner account with running Ubuntu 24.04 instance
- Tailscale installed on **both** Hetzner server AND your Mac
- Telegram bot token
- Google credentials set up in n8n

---

## Step 1: SSH into Hetzner Server

On your Mac, open Terminal and run:

```bash
ssh -i ~/.ssh/id_ed25519 root@<hetzner-ip>
```

Replace `<hetzner-ip>` with your Hetzner instance IP (from Hetzner dashboard).

Example:
```bash
ssh -i ~/.ssh/id_ed25519 root@178.105.157.36
```

You should be logged in immediately (no password needed).

---

## Step 2: Navigate to Your Project

```bash
cd ~/n8n-expense-tracker-reimbursement
```

---

## Step 3: Verify Docker & n8n are Running

```bash
docker-compose ps
```

You should see:
```
NAME                                      IMAGE              STATUS
n8n-expense-tracker-reimbursement-n8n-1   n8nio/n8n:latest   Up X minutes
```

**If NOT running**, start it:

```bash
docker-compose up -d
sleep 10
docker-compose ps
```

---

## Step 4: Verify Tailscale Daemon is Running

```bash
sudo systemctl status tailscaled
```

Should show: `Active: active (running)`

**If NOT running:**

```bash
sudo systemctl start tailscaled
sudo systemctl enable tailscaled
```

---

## Step 5: Verify Tailscale Funnel Service

```bash
sudo systemctl status tailscale-funnel
```

Should show: `Active: active (running)`

**If NOT running:**

```bash
sudo systemctl start tailscale-funnel
sudo systemctl enable tailscale-funnel
```

---

## Step 6: Get Your Tailscale URL

```bash
sudo tailscale status
```

Look for the line that shows your device. You should see something like:

```
100.87.87.107  ubuntu-24  marksaulambrose@  linux  -
```

Your Tailscale URL is: `https://ubuntu-24.tail7cc13b.ts.net`

(Note: Replace `tail7cc13b` with your actual Tailscale domain)

---

## Step 7: Access n8n from Your Mac

**On your Mac**, make sure Tailscale is running:

```bash
sudo tailscale up
```

(If already running, this just verifies it)

Then open your browser and go to:

```
https://ubuntu-24.tail7cc13b.ts.net
```

You should see **n8n login page** ✅

---

## Step 8: Verify Telegram Webhook is Set

Back in your Hetzner terminal:

```bash
TOKEN="8961540778:AAEkCFlbGFN43YT1Hq2_aORtqURoex_o_k8"
TAILSCALE_URL="https://ubuntu-24.tail7cc13b.ts.net"

curl "https://api.telegram.org/bot${TOKEN}/getWebhookInfo"
```

You should see:

```json
{
  "ok": true,
  "result": {
    "url": "https://ubuntu-24.tail7cc13b.ts.net/webhook/00aa5424-29b7-4299-951e-93c879e9deb5/webhook",
    "has_custom_certificate": false,
    "pending_update_count": 0
  }
}
```

**If the URL is empty or wrong**, set it:

```bash
curl "https://api.telegram.org/bot${TOKEN}/setWebhook?url=${TAILSCALE_URL}/webhook/00aa5424-29b7-4299-951e-93c879e9deb5/webhook"
```

---

## Step 9: Test the Workflow

1. Open Telegram
2. Send a **receipt photo** to your bot
3. Wait 2-3 seconds
4. Check your **Google Sheets** — the expense should appear ✅

---

## Step 10: Monitor Logs (Optional)

If something doesn't work, check n8n logs:

```bash
docker-compose logs n8n -f
```

(Press Ctrl+C to stop)

---

## Daily Startup Checklist

Every time you power on the Hetzner instance or restart services:

- [ ] SSH into Hetzner: `ssh -i ~/.ssh/id_ed25519 root@<ip>`
- [ ] Check Docker: `docker-compose ps`
- [ ] Check Tailscale daemon: `sudo systemctl status tailscaled`
- [ ] Check Funnel: `sudo systemctl status tailscale-funnel`
- [ ] On Mac, run: `sudo tailscale up`
- [ ] Open: `https://ubuntu-24.tail7cc13b.ts.net`
- [ ] Send test receipt to Telegram bot

---

## Troubleshooting

**Can't access the Tailscale URL from Mac browser?**
- Is Tailscale running on your Mac? (`sudo tailscale up`)
- Did you sign in with the same Google account?
- Try: `sudo tailscale status` on both machines

**Telegram bot not receiving messages?**
- Check webhook: `curl "https://api.telegram.org/bot${TOKEN}/getWebhookInfo"`
- Check n8n logs: `docker-compose logs n8n | grep webhook`

**n8n not running?**
- Restart it: `docker-compose restart n8n`
- Check logs: `docker-compose logs n8n`

**Tailscale Funnel not working?**
- Restart: `sudo systemctl restart tailscale-funnel`
- Check: `sudo systemctl status tailscale-funnel`
- Or run manually: `sudo /usr/bin/tailscale funnel 5678`

---

## Quick Commands Reference

```bash
# SSH into server
ssh -i ~/.ssh/id_ed25519 root@<hetzner-ip>

# Navigate to project
cd ~/n8n-expense-tracker-reimbursement

# Check all services
docker-compose ps
sudo systemctl status tailscaled
sudo systemctl status tailscale-funnel

# Start services if down
docker-compose up -d
sudo systemctl start tailscaled
sudo systemctl start tailscale-funnel

# View logs
docker-compose logs n8n -f

# Verify webhook
curl "https://api.telegram.org/bot${TOKEN}/getWebhookInfo"

# On Mac, enable Tailscale
sudo tailscale up
```

---

## Infrastructure Summary

| Component | Status | Cost |
|-----------|--------|------|
| Hetzner VPS (Ubuntu 24.04) | Running | €2.49/month |
| Docker + n8n | Running | Included in VPS |
| Tailscale Funnel | Running | Free |
| **Total Monthly Cost** | | **€2.49** |

---

## Telegram Bot Details

- **Bot token:** 8961540778:AAEkCFlbGFN43YT1Hq2_aORtqURoex_o_k8
- **Webhook URL:** `https://ubuntu-24.tail7cc13b.ts.net/webhook/00aa5424-29b7-4299-951e-93c879e9deb5/webhook`
- **n8n path:** `/webhook/00aa5424-29b7-4299-951e-93c879e9deb5/webhook`

---

## Last Updated

July 8, 2026

**Next steps after startup:**
1. Monitor the bot for 24 hours
2. Make sure receipts are being processed correctly
3. Keep Tailscale running on your Mac when you need to access n8n
