# Game Schedule Bot V3

Discord game-event schedule bot with a live web dashboard. This is a clean project and does not use Discord webhooks.

## Features
- Thai Discord slash commands: `/เปิดประเทศ`, `/ตาราง`, `/รอบถัดไป`, `/ตั้งค่ารอบ`, `/รีเซ็ต`
- Configurable event categories and intervals
- Five default schedule categories carried over as editable starting values
- Five-minute reminders in the channel where `/เปิดประเทศ` was used
- Automatic schedule reset at 06:00 and 18:00 Thailand time
- Web dashboard at `/`, JSON API at `/api/state`, health endpoint at `/health`
- One aiohttp web server, started once, bound to `0.0.0.0:$PORT`

## Local run
1. Install Python 3.10+.
2. `pip install -r requirements.txt`
3. Run `python bot.py`. On the first local run, the program securely asks for your Bot Token (input is hidden) and saves it to `.env`. Later runs do not require entering it again.

## Render
1. Push this folder to a new GitHub repository.
2. Create a Render **Web Service** from that repository.
3. Build command: `pip install -r requirements.txt`
4. Start command: `python bot.py`
5. Add environment variable `DISCORD_BOT_TOKEN` with your bot token (required for hosted services; they cannot securely prompt for interactive input).
6. In Discord Developer Portal, enable the bot and invite it with `bot` and `applications.commands` scopes. Grant Send Messages and Embed Links permissions.
7. Open the Render service URL. `/health` should return JSON with status `ok`.

## Important
- Slash commands do not require Message Content Intent. This project intentionally does not enable it.
- Voice dependencies (PyNaCl / dave) are not needed because this bot has no voice features.
- No Discord webhook is used.
- The default schedule values are starting values based on the earlier schedule. Change them with `/ตั้งค่ารอบ`.
- Local JSON state is stored in `bot_state.json`. On Render's free ephemeral filesystem, state may be lost when the service is replaced/redeployed. Use a persistent disk or external database if durable state is required.
- Never commit `.env` or share your bot token. If a token has been exposed, reset it in the Discord Developer Portal.


## การแจ้งเตือนเวอร์ชันปรับธีม Unknown
- Discord Bot แจ้งเตือนก่อนกิจกรรมเริ่ม 2 นาที และแจ้งอีกครั้งเมื่อถึงเวลาเริ่ม
- Dashboard มีปุ่มเปิด/ปิดเสียงแจ้งเตือนในเบราว์เซอร์ ต้องกดเปิดเสียงอย่างน้อยหนึ่งครั้งหลังเปิดหน้าเว็บ
- หน้าเว็บใช้ธีมขาวดำ Gothic และหัวเรื่อง “กิจกรรมเมือง Private แก๊ง Unknown”
- เสียงบนหน้าเว็บทำงานขณะเปิดหน้า Dashboard อยู่เท่านั้น และขึ้นอยู่กับการอนุญาตเสียงของเบราว์เซอร์

## ระบบเสียงประกาศบน Dashboard

- เปิดหน้า Dashboard แล้วกด **เปิดเสียงแจ้งเตือน** เพื่ออนุญาตเสียงในเบราว์เซอร์
- ระบบพูดชื่อกิจกรรมถัดไปเป็นภาษาไทยทุก 3 นาที
- พูดเตือนก่อนเริ่มกิจกรรม 2 นาที และพูดอีกครั้งเมื่อถึงเวลาเริ่ม
- ใช้ปุ่ม **ทดสอบเสียงพูด** เพื่อตรวจสอบเสียงได้
- ต้องเปิดหน้า Dashboard ค้างไว้ และเบราว์เซอร์ต้องไม่ถูกปิดหรือพักแท็บ
- เสียงพูดใช้ความสามารถ Text-to-Speech ของเบราว์เซอร์ หากไม่มีเสียงภาษาไทยติดตั้ง อาจใช้เสียงสำรองของระบบ

กิจกรรมที่ผ่านมาในตารางจะแสดงแบบจาง ส่วนกิจกรรมถัดไปจะแสดงตัวหนาและพื้นสว่างเพื่อให้เห็นชัดเจน


## การจัดตารางแนวนอนและแก้ชื่อหมวด

- Dashboard เรียงการ์ดหมวดกิจกรรมเป็นแนวนอนจากซ้ายไปขวา สามารถเลื่อนในแนวนอนได้เมื่อมีหลายหมวด
- บนหน้าจอมือถือ การ์ดจะแสดงทีละส่วนและเลื่อนแนวนอนได้
- แก้ชื่อหมวดจาก “กล่องเทีย” เป็น “กล่องเทียร์” ในคำสั่งและหน้า Dashboard
- เมื่อเปิดระบบด้วยไฟล์สถานะเก่าที่มีชื่อ “กล่องเทีย” ระบบจะย้ายชื่อเป็น “กล่องเทียร์” โดยคงเวลารอบเดิมไว้


## ตั้งค่า Discord Token แบบไม่ต้องใช้คำสั่ง set (Windows)

- ติดตั้งแพ็กเกจด้วย `pip install -r requirements.txt`
- รัน `python bot.py` ได้เลย
- ครั้งแรกโปรแกรมจะถาม Bot Token แบบซ่อนตัวอักษรขณะพิมพ์ และบันทึกลงไฟล์ `.env` ให้อัตโนมัติ
- ครั้งถัดไปเพียงรัน `python bot.py` ไม่ต้องใช้คำสั่ง `set` และไม่ต้องป้อน Token ซ้ำ
- เก็บไฟล์ `.env` ไว้ในโฟลเดอร์โปรเจกต์ ห้ามส่งให้ผู้อื่นหรืออัปโหลดขึ้น GitHub


## แก้ไข Render: dashboard/assets ไม่พบ
- ต้องอัปโหลดทั้งโฟลเดอร์ `dashboard/` พร้อม `index.html` และ `assets/` ไปยัง GitHub
- เวอร์ชันนี้สร้าง `dashboard/assets/` ให้อัตโนมัติหากไม่มี เพื่อไม่ให้เว็บล้มตอนเริ่มระบบ
- หากไฟล์ภาพ `uk-mark.png` หรือ `unknown-art.jpg` ไม่ได้ถูก commit ขึ้น GitHub รูปโลโก้/ลายน้ำจะไม่แสดง แต่บอทและ Dashboard จะยังเริ่มทำงานได้


## Render deploy layout (สำคัญ)
- แตก ZIP นี้แล้วให้อัปโหลด "ไฟล์และโฟลเดอร์ภายใน ZIP" ขึ้น GitHub ที่ระดับ root ของ repository โดยตรง
- ต้องเห็น `bot.py`, `requirements.txt`, `render.yaml` และโฟลเดอร์ `dashboard/` อยู่ระดับเดียวกัน
- ใน Render ให้ตั้ง Root Directory เป็นค่าว่าง (หรือ `.`), Build Command เป็น `pip install -r requirements.txt` และ Start Command เป็น `python bot.py`
- เพิ่ม `DISCORD_BOT_TOKEN` ใน Render Environment Variables เอง ห้ามอัปโหลด `.env` ขึ้น GitHub
