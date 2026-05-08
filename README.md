# Fix Render Free Tier Sleeping with Pipedream + cron-job.org

🇹🇭 [อ่านเป็นภาษาไทย](./README.th.md)

> Render's Free plan **spins down** services after a period of inactivity, causing the first request to take a long time or timeout entirely. This article shares a solution that actually works — after trying GitHub Actions and experiencing a 3-hour delay.

---

## Render Free Tier Limitations

There are 2 key limitations to be aware of:

### 1. Spin Down After 15 Minutes

If no HTTP requests come in for **15 minutes**, Render automatically spins down the service. When a new request arrives, it must wait for a cold start which takes approximately **~50 seconds**, causing users to wait or timeout.

**Fix:** Ping every 14 minutes during working hours to keep the service awake.

### 2. 750 Hours/Month Free Compute Hours

Render provides **750 free compute hours/month** shared across all services in your account.

With **2 services**, keeping them awake 24/7 would use `2 × 24 × 31 = 1,488 hours/month` — way over the limit.

**Fix:** Only wake the services during working hours **08:00–17:59**.

```
2 services × 10 hours/day × 31 days = 620 hours/month ✅ (under 750)
```

> **Note:** Render has a built-in [Cron Jobs](https://render.com/docs/cronjobs) feature, but it requires a paid plan and is not available on Free tier.

---

## Why Not GitHub Actions?

Initially tried GitHub Actions with a scheduled cron workflow, but encountered:

- GitHub Actions cron **does not guarantee timing** — delays of 5–30 minutes are normal
- In worst cases, delays of **1–3 hours** during peak load
- Scheduled workflows are **auto-disabled after 60 days** of repository inactivity

GitHub Actions is simply not suitable for time-sensitive scheduled tasks.

---

## Solution: Pipedream + cron-job.org

Two tools working together, each with a distinct role.

---

## Part 1: Pipedream — Morning Wake-Up (Cold Start)

[Pipedream](https://pipedream.com) is a workflow automation platform with a free plan.

### Workflow Structure

```
trigger (Daily at 07:50 AM Asia/Bangkok)
    ↓
Ping_service_1 (HTTP GET)
    ↓
Ping_service_2 (HTTP GET)
```

### Why Pipedream for the Morning Wake-Up?

Cold start takes approximately **~50 seconds** — longer than cron-job.org's free plan timeout of **30 seconds**. Using cron-job.org for the morning wake-up would cause the job to fail every day.

Pipedream handles long-running requests without a strict timeout, making it perfect for cold starts.

### Why 07:50 and Not 08:00?

Since cold start takes ~50 seconds, waking at exactly 08:00 means users arriving at 08:00 would still be waiting. Waking 10 minutes early ensures the service is fully ready before working hours begin.

### Why Not GitHub Actions Instead?

| | GitHub Actions | Pipedream |
|---|---|---|
| Timezone support | ❌ UTC only | ✅ Configurable |
| Timing accuracy | ⚠️ Hours of delay possible | ✅ On time |
| Auto-disable | ❌ After 60 days inactive | ✅ Never |
| Timeout | ❌ May timeout | ✅ Handles ~50s cold start |
| Free | ✅ | ✅ (with limits) |

### Setup: Trigger

1. Create a new workflow in Pipedream
2. Choose **Schedule** as the trigger
3. Select the **CRON** tab and enter:
   ```
   50 7 * * *
   ```
4. Set Timezone to `Asia/Bangkok` (or `Asia/Ho_Chi_Minh` — same UTC+7)

### Setup: HTTP Step

1. Click `+` to add a new step
2. Choose **Send any HTTP Request**
3. Configure:
   - Method: `GET`
   - URL: `https://your-service.onrender.com/ping`
4. Click **Test** — if it shows **Success**, it's working
5. Repeat for each service you want to wake
6. Click **Deploy**

> **Note:** Your backend needs a `/ping` endpoint. See the example below.

---

## Part 2: cron-job.org — Keep-Alive During the Day

[cron-job.org](https://cron-job.org) is a free cron service. After Pipedream wakes Render in the morning, the service responds in well under 30 seconds — within cron-job.org's free timeout limit.

### Setup

1. Sign up at [cron-job.org](https://cron-job.org) (free)
2. Create a new cronjob:
   - **Title:** Ping your-service
   - **URL:** `https://your-service.onrender.com/ping`
   - **Schedule:** Custom — every 14 minutes, hours 8–17
3. Enable **Save responses in job history** for easy debugging
4. Enable notifications after 3 consecutive failures

### Crontab Expression

```
*/14 8-17 * * *
```

Pings every 14 minutes from 8 AM to 5 PM.

> **Why 14 minutes?** Render spins down after **15 minutes** of inactivity. Pinging every 14 minutes guarantees the service stays awake throughout working hours.

---

## Backend: /ping Endpoint (Node.js + Express)

```js
app.get('/ping', (req, res) => {
  res.json({ status: 'ok' });
});
```

---

## Overview

```
07:50  →  Pipedream wakes Render (cold start ~50s)
08:00  →  Service ready + cron-job.org starts pinging every 14 min
17:59  →  cron-job.org stops → Render sleeps (saves compute hours)
```

- **Pipedream** — handles the slow cold start, no 30s timeout blocking it
- **cron-job.org** — keeps the service alive during the day, fast responses well within timeout

Limiting wake time to 08:00–17:59 uses only **620 hours/month** — safely under the 750-hour free limit across 2 services.

---

## Cost

| Tool | Plan | Cost |
|---|---|---|
| Pipedream | Free | $0 |
| cron-job.org | Free | $0 |
| Render | Free | $0 |
| **Total** | | **$0/month** |

---

Tested and working — Render hasn't gone to sleep since. Hope this helps anyone facing the same issue! 🚀
