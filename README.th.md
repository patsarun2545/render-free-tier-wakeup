# แก้ปัญหา Render Free Tier หลับ ด้วย Pipedream + cron-job.org

🇬🇧 [Read in English](./README.md)

> Render แผน Free จะ "หลับ" (spin down) เมื่อไม่มี traffic เข้ามาสักพัก ทำให้ request แรกหลังจากนั้นช้ามาก หรือ timeout ไปเลย บทความนี้จะแชร์วิธีที่ใช้ได้จริง หลังจากลองใช้ GitHub Actions แล้วเจอปัญหา delay ถึง 3 ชั่วโมง

---

## ข้อจำกัดของ Render Free Tier

Render แผนฟรีมี 2 ข้อจำกัดหลักที่ต้องระวัง:

### 1. Spin Down หลัง 15 นาที

ถ้าไม่มี HTTP request เข้ามานาน **15 นาที** Render จะ spin down service อัตโนมัติ เมื่อมี request เข้ามาใหม่ต้องรอ cold start ซึ่งจากที่ทดสอบจริงใช้เวลาประมาณ **~50 วินาที** ทำให้ผู้ใช้รอนานหรือ timeout

**วิธีแก้:** ping ทุก 14 นาที ในช่วงเวลาที่ต้องการให้ service ตื่น

### 2. 750 ชั่วโมง/เดือน Free Compute Hours

Render ให้ free compute hours รวม **750 ชั่วโมง/เดือน** สำหรับทุก service ในบัญชี ถ้ามีหลาย service ชั่วโมงจะถูกนับรวมกัน

กรณีนี้มี **2 services** ถ้าปลุกตลอด 24 ชั่วโมงจะใช้ `2 × 24 × 31 = 1,488 ชั่วโมง/เดือน` ซึ่งเกิน limit มาก

**วิธีแก้:** ปลุกเฉพาะช่วงเวลาทำงาน **08:00–17:59** เท่านั้น

```
2 services × 10 ชั่วโมง/วัน × 31 วัน = 620 ชั่วโมง/เดือน ✅ (ไม่เกิน 750)
```

> **หมายเหตุ:** Render มีฟีเจอร์ [Cron Jobs](https://render.com/docs/cronjobs) ในตัวอยู่แล้ว แต่ต้องใช้แผนที่เสียเงิน ไม่รองรับแผน Free ดังนั้นถ้าอยากประหยัดค่าใช้จ่ายต้องหาทางออกอื่น

---

## ทำไมไม่ใช้ GitHub Actions?

ตอนแรกแก้ด้วย GitHub Actions ตั้ง cron ไว้ปลุก Render ทุกเช้า แต่เจอว่า:

- GitHub Actions cron **ไม่รับประกันเวลา** — delay 5–30 นาทีถือว่าปกติ
- ในกรณีที่โชคร้าย delay ได้ **เกิน 1–3 ชั่วโมง** ในช่วง peak load
- ถ้า repo ไม่มี activity นาน **60 วัน** GitHub จะ disable scheduled workflow อัตโนมัติ

สรุปคือ GitHub Actions ไม่เหมาะกับงานที่ต้องการความแม่นยำด้านเวลา

---

## วิธีแก้: ใช้ Pipedream + cron-job.org คู่กัน

ใช้ 2 เครื่องมือทำงานร่วมกัน แต่ละอันรับหน้าที่ต่างกัน

---

## ส่วนที่ 1: Pipedream — ปลุกตอนเช้า (Cold Start)

[Pipedream](https://pipedream.com) เป็น workflow automation platform ที่มีแผนฟรี สร้าง workflow ชื่อ `render-wakeup` ไว้ดังนี้

### โครงสร้าง Workflow

```
trigger (Daily at 07:50 AM Asia/Bangkok)
    ↓
Ping_service_1 (HTTP GET)
    ↓
Ping_service_2 (HTTP GET)
```

### ทำไมต้องใช้ Pipedream ปลุกตอนเช้า?

cold start ของ Render ใช้เวลาประมาณ **~50 วินาที** ซึ่งเกิน timeout ของ cron-job.org แผนฟรีที่จำกัดไว้แค่ **30 วินาที** — ถ้าใช้ cron-job.org ปลุก job จะ fail ทุกเช้า

Pipedream รองรับ request ที่ใช้เวลานานได้ จึงเหมาะกับการปลุก cold start

### ทำไมปลุก 07:50 ไม่ใช่ 08:00?

เพราะ cold start กินเวลา ~50 วินาที ถ้าปลุกตอน 08:00 ผู้ใช้คนแรกที่เข้ามาตอน 08:00 จะยังต้องรอ service ตื่น การปลุกก่อน 10 นาทีทำให้มั่นใจว่า service พร้อมรับงานก่อนเวลาทำงานจริง

### ทำไมไม่ใช้ GitHub Actions แทน?

| | GitHub Actions | Pipedream |
|---|---|---|
| Timezone support | ❌ UTC only | ✅ เลือก timezone ได้ |
| ความแม่นยำ | ⚠️ delay ได้หลายชั่วโมง | ✅ ตรงเวลา |
| Auto-disable | ❌ หลัง 60 วัน inactive | ✅ ไม่มี |
| Timeout | ❌ อาจ timeout | ✅ รับ cold start ~50 วิ ได้ |
| ฟรี | ✅ | ✅ (มี limit) |

### วิธีตั้งค่า Trigger

1. สร้าง workflow ใหม่ใน Pipedream
2. เลือก trigger เป็น **Schedule**
3. เลือก tab **CRON** แล้วใส่ expression:
   ```
   50 7 * * *
   ```
4. ตั้ง Timezone เป็น `Asia/Bangkok` (หรือ `Asia/Ho_Chi_Minh` — เวลาเดียวกัน UTC+7 ใช้แทนกันได้ถ้าหาไม่เจอ)

### วิธีตั้งค่า HTTP Step

1. กด `+` เพิ่ม step ใหม่
2. เลือก **Send any HTTP Request**
3. ตั้งค่า:
   - Method: `GET`
   - URL: `https://your-service.onrender.com/ping`
4. กด Test — ถ้าขึ้น **Success** แสดงว่าใช้งานได้
5. ทำซ้ำสำหรับทุก service ที่ต้องการปลุก
6. กด **Deploy**

> **หมายเหตุ:** ต้องมี `/ping` endpoint ใน backend ของคุณด้วย ดูตัวอย่างด้านล่าง

---

## ส่วนที่ 2: cron-job.org — Keep-Alive ระหว่างวัน

[cron-job.org](https://cron-job.org) เป็นบริการ cron ฟรี รับหน้าที่ ping ทุก 14 นาทีระหว่างวันเพื่อไม่ให้ Render หลับอีก หลังจาก Pipedream ปลุกแล้ว service จะ response เร็วกว่า 30 วินาทีแน่นอน จึงไม่เกิน timeout

### วิธีตั้งค่า

1. สมัครบัญชีที่ [cron-job.org](https://cron-job.org) (ฟรี)
2. สร้าง cronjob ใหม่:
   - **Title:** Ping your-service
   - **URL:** `https://your-service.onrender.com/ping`
   - **Schedule:** Custom — ทุก 14 นาที ในช่วงเวลา 8:00–17:00
3. เปิด **Save responses in job history** เพื่อ debug ง่าย
4. เปิด notification เมื่อ job fail ติดกัน 3 ครั้ง

### Crontab Expression ที่ใช้

```
*/14 8-17 * * *
```

หมายความว่า: ping ทุก 14 นาที ตั้งแต่ 8 โมงเช้าถึง 5 โมงเย็น

> **ทำไม 14 นาที?** Render จะ spin down หลังจากไม่มี request **15 นาที** การ ping ทุก 14 นาทีจึงการันตีว่า service จะตื่นตลอด และ response จาก service ที่ตื่นแล้วจะเร็วกว่า 30 วินาทีแน่นอน ไม่เกิน timeout ของ cron-job.org

---

## Backend: /ping Endpoint (Node.js + Express)

```js
app.get('/ping', (req, res) => {
  res.json({ status: 'ok' });
});
```

---

## สรุปภาพรวม

```
07:50 น.  →  Pipedream ปลุก Render (cold start ~50 วิ)
08:00 น.  →  service พร้อมใช้งาน + cron-job.org เริ่ม ping ทุก 14 นาที
17:59 น.  →  cron-job.org หยุด ping → Render หลับได้ (ประหยัด hours)
```

- **Pipedream** — รับมือ cold start ~50 วิ ได้ ไม่มี timeout มาขวาง
- **cron-job.org** — keep-alive ระหว่างวัน response เร็ว ไม่เกิน timeout 30 วิ

การจำกัดเวลาปลุกแค่ 08:00–17:59 ทำให้ใช้ชั่วโมงเพียง **620 ชั่วโมง/เดือน** ไม่เกิน limit 750 ชั่วโมง แม้จะมี 2 services

---

## ค่าใช้จ่าย

| เครื่องมือ | แผนที่ใช้ | ค่าใช้จ่าย |
|---|---|---|
| Pipedream | Free | $0 |
| cron-job.org | Free | $0 |
| Render | Free | $0 |
| **รวม** | | **$0/เดือน** |

---

ลองใช้วิธีนี้แล้ว Render ไม่หลับอีกเลยครับ หวังว่าจะเป็นประโยชน์สำหรับใครที่เจอปัญหาเดียวกัน 🚀
