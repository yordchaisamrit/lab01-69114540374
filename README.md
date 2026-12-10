# TextKit Lab 4

TextKit เป็นโปรแกรมตัวอย่างสำหรับจัดการข้อความในวิชา First-year Project โค้ดประมวลผลข้อความอยู่ใน `app/textkit.py`; Lab 4 ตั้งค่าแอปผ่าน environment variables และไฟล์ `.env`.

## การติดตั้ง / Installation

ต้องมี Python 3.12 ขึ้นไปและ `uv` จากโฟลเดอร์รากของ repo สร้าง virtual environment และติดตั้ง dependencies:

```powershell
uv venv --python 3.12
uv pip install -r requirements.txt
```

## การตั้งค่า / Configuration

คัดลอก `.env.example` เป็น `.env` แล้วกำหนด `APP_NAME`, `API_KEY`, `MAX_WORDS` และ `STUDENT_ID` ให้ตรงกับเครื่องนี้ ใช้เฉพาะ demo key ที่ให้มากับ ZIP ทางการของ Lab 4 และอย่าใส่ key ของบริการจริง ไฟล์ `.env` ถูก ignore และไม่ควร commit; `.env.example` ใช้บอกชื่อค่าที่ต้องตั้งโดยไม่มีความลับ

`app/config.py` โหลด `.env` ด้วย `load_dotenv()` และอ่านค่าผ่าน `os.getenv()` โดยแปลง `MAX_WORDS` เป็นจำนวนเต็ม

## การใช้งาน / Usage

รันจากโฟลเดอร์รากของ repo:

```powershell
uv run --no-project python main.py
uv run --no-project pytest -q
uv run --no-project python scripts/env_report.py
```

`env_report.py` สร้าง `env_report.txt` โดยรายงานสถานะว่าตั้ง key แล้วหรือไม่ แต่ไม่แสดงค่า key

## ผู้จัดทำ / Author

Yordchai Samrit — รหัสนักศึกษา 69114540374
