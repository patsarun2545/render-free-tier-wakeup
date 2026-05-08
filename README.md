# แก้ปัญหา Render Free Tier หลับ ด้วย Pipedream + cron-job.org

> Render แผน Free จะ "หลับ" (spin down) เมื่อไม่มี traffic เข้ามาสักพัก ทำให้ request แรกหลังจากนั้นช้ามาก หรือ timeout ไปเลย บทความนี้จะแชร์วิธีที่ใช้ได้จริง หลังจากลองใช้ GitHub Actions แล้วเจอปัญหา delay ถึง 3 ชั่วโมง

---

## ปัญหาเดิม: GitHub Actions Cron ไม่แม่นยำ

ตอนแรกแก้ด้วย GitHub Actions ตั้ง cron ไว้ปลุก Render ทุกเช้า แต่เจอว่า:

- GitHub Actions cron **ไม่รับประกันเวลา** — delay 5–30 นาทีถือว่าปกติ
- ในกรณีที่โชคร้าย delay ได้ **เกิน 1–3 ชั่วโมง** ในช่วง peak load
- ถ้า repo ไม่มี activity นาน **60 วัน** GitHub จะ disable scheduled workflow อัตโนมัติ

สรุปคือ GitHub Actions ไม่เหมาะกับงานที่ต้องการความแม่นยำด้านเวลา

> **หมายเหตุ:** Render มีฟีเจอร์ [Cron Jobs](https://render.com/docs/cronjobs) ในตัวอยู่แล้ว แต่ต้องใช้แผนที่เสียเงิน ไม่รองรับแผน Free ดังนั้นถ้าอยากประหยัดค่าใช้จ่ายต้องหาทางออกอื่น

---

## วิธีแก้: ใช้ Pipedream + cron-job.org คู่กัน

ใช้ 2 เครื่องมือทำงานร่วมกัน เพื่อความมั่นใจว่า Render จะถูกปลุกทุกเช้าตรงเวลา

---

## ส่วนที่ 1: Pipedream — ตัว Trigger หลัก

[Pipedream](https://pipedream.com) เป็น workflow automation platform ที่มีแผนฟรี สร้าง workflow ชื่อ `render-wakeup` ไว้ดังนี้

### โครงสร้าง Workflow

```
trigger (Daily at 07:50 AM Asia/Ho_Chi_Minh)
    ↓
Ping_dress_rental_web (HTTP GET)
    ↓
Ping_rental_management (HTTP GET)
```

### ทำไมต้องใช้ Pipedream ปลุกตอนเช้า?

การปลุก Render จาก cold start ครั้งแรกกินเวลา **นานกว่า 30 วินาที** เสมอ

ปัญหาคือ cron-job.org แผนฟรีตั้ง timeout ได้สูงสุดแค่ **30 วินาที** ซึ่งไม่พอ — job จะ fail ทุกครั้งที่ Render ยังไม่ตื่นทัน

Pipedream จึงเหมาะกับหน้าที่นี้กว่า เพราะรองรับ request ที่ใช้เวลานานได้

### ข้อดีของ Pipedream เทียบกับ GitHub Actions

| | GitHub Actions | Pipedream |
|---|---|---|
| Timezone support | ❌ UTC only | ✅ เลือก timezone ได้ |
| ความแม่นยำ | ⚠️ delay ได้หลายชั่วโมง | ✅ ตรงเวลา |
| Auto-disable | ❌ หลัง 60 วัน inactive | ✅ ไม่มี |
| Timeout | ✅ สูง | ✅ สูง รับ cold start ได้ |
| ฟรี | ✅ | ✅ (มี limit) |

### วิธีตั้งค่า Trigger

1. สร้าง workflow ใหม่ใน Pipedream
2. เลือก trigger เป็น **Schedule**
3. เลือก tab **CRON** แล้วใส่ expression:
   ```
   50 7 * * *
   ```
4. ตั้ง Timezone เป็น `Asia/Ho_Chi_Minh` (หรือ `Asia/Bangkok` — เวลาเดียวกัน UTC+7)

### วิธีตั้งค่า HTTP Step

1. กด `+` เพิ่ม step ใหม่
2. เลือก **Send any HTTP Request**
3. ตั้งค่า:
   - Method: `GET`
   - URL: `https://your-service.onrender.com/ping`
4. กด Test — ถ้าขึ้น **Success** แสดงว่าใช้งานได้
5. ทำซ้ำสำหรับทุก service ที่ต้องการปลุก
6. กด **Deploy**

> **หมายเหตุ:** ต้องมี `/ping` endpoint ใน backend ของคุณด้วย ให้ return อะไรก็ได้ เช่น `{ "status": "ok" }`

---

## ส่วนที่ 2: cron-job.org — Backup และ Keep-Alive ระหว่างวัน

[cron-job.org](https://cron-job.org) เป็นบริการ cron ฟรี ใช้เป็น backup และ ping ถี่ขึ้นระหว่างวันเพื่อไม่ให้ Render หลับ

### วิธีตั้งค่า

1. สมัครบัญชีที่ [cron-job.org](https://cron-job.org) (ฟรี)
2. สร้าง cronjob ใหม่:
   - **Title:** Ping dress-rental-web
   - **URL:** `https://your-service.onrender.com/ping`
   - **Schedule:** Custom — ทุก 14 นาที ในช่วงเวลา 8:00–17:00
3. เปิด **Save responses in job history** เพื่อ debug ง่าย
4. เปิด notification เมื่อ job fail ติดกัน 3 ครั้ง

### Crontab Expression ที่ใช้

```
*/14 8-17 * * *
```

หมายความว่า: ping ทุก 14 นาที ตั้งแต่ 8 โมงเช้าถึง 5 โมงเย็น (ในช่วงเวลาทำงาน)

> **ทำไม 14 นาที?** Render จะ spin down หลังจากไม่มี request **15 นาที** การ ping ทุก 14 นาทีจึงการันตีว่า service จะตื่นตลอด

---

## สรุปภาพรวม

```
07:50 น.  →  Pipedream ปลุก Render (ก่อนเวลาทำงาน)
08:00 น.  →  cron-job.org เริ่ม ping ทุก 14 นาที
17:00 น.  →  cron-job.org หยุด ping (นอกเวลาทำงาน)
```

ใช้ 2 เครื่องมือแบบนี้:
- **Pipedream** — ปลุกตอนเช้า รับมือ cold start ได้ เพราะไม่มีข้อจำกัด timeout 30 วินาที
- **cron-job.org** — keep-alive ระหว่างวัน หลังจาก Render ตื่นแล้ว ping ทุก 14 นาทีไม่ให้หลับอีก (response เร็ว ไม่เกิน 30 วินาที)

---

## ค่าใช้จ่าย

| เครื่องมือ | แผนที่ใช้ | ค่าใช้จ่าย |
|---|---|---|
| Pipedream | Free | $0 |
| cron-job.org | Free | $0 |
| Render | Free | $0 |
| **รวม** | | **$0/เดือน** |

---

## สิ่งที่ต้องมีใน Backend

ต้องเพิ่ม `/ping` endpoint ใน backend ก่อน ตัวอย่างเช่น:

**Express.js**
```js
app.get('/ping', (req, res) => {
  res.json({ status: 'ok' });
});
```

**FastAPI**
```python
@app.get("/ping")
def ping():
    return {"status": "ok"}
```

---

ลองใช้วิธีนี้แล้ว Render ไม่หลับอีกเลยครับ หวังว่าจะเป็นประโยชน์สำหรับใครที่เจอปัญหาเดียวกัน 🚀
