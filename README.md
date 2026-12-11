# TextKit Lab 4

TextKit เป็นโปรแกรมจัดการข้อความสำหรับวิชา First-year Project ใน Lab 4 เราตั้งค่าแอปผ่าน environment variables และเก็บค่าประจำเครื่องไว้ในไฟล์ `.env`

## การติดตั้ง

ต้องมี Python 3.12 ขึ้นไปและ `uv` เปิด terminal ที่โฟลเดอร์รากของ repository แล้วรัน:

```powershell
uv venv --python 3.12
uv pip install -r requirements.txt
```

## การตั้งค่า

คัดลอก `.env.example` เป็น `.env` แล้วกำหนด `APP_NAME`, `API_KEY`, `MAX_WORDS` และ `STUDENT_ID` ให้ตรงกับเครื่องนี้ ใช้เฉพาะ demo key จาก ZIP ทางการของ Lab 4 ห้ามใช้ key ของบริการจริงหรือ commit ไฟล์ `.env`

## การรัน

รันคำสั่งจากโฟลเดอร์รากของ repository:

```powershell
uv run --no-project python main.py
uv run --no-project pytest -q
uv run --no-project python scripts/env_report.py
```

## ผู้จัดทำ

Yordchai Samrit — รหัสนักศึกษา 69114540374
