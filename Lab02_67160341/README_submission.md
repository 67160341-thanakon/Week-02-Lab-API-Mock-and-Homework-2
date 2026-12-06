# Lab 02 Submission

ชื่อ-นามสกุล: รัชตะ วงษ์สาคู  รหัสนักศึกษา: 67160234

## วิธีติดตั้งและรัน

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r 03_Starter_Code\requirements.txt -r 04_Mock_Services\requirements.txt
```

เปิด 3 terminals โดย activate `.venv` ในแต่ละหน้าต่าง: รัน `python schedule_service.py` และ `python room_service.py` จาก `04_Mock_Services`; รัน `python main.py` จาก `03_Starter_Code` แล้วเปิด `http://127.0.0.1:7860`.

## ผลงาน

- ทำ Task A: เรียก Schedule และ Room APIs ผ่าน HTTP พร้อม timeout และจัดการ connection, HTTP และ JSON errors
- ทำ Task B: รวมตารางเรียนกับการค้นหาห้อง คำนวณเวลาหลังเลิกเรียน และจัดการกรณีไม่มีคาบหรือเหลือเวลาน้อย
- ทำ Task C: จำแนก schedule, room, integrated และ unknown โดยตรวจ integrated ก่อน
- UI และ mock services ใช้ตาม starter project โดยไม่แก้ mock services หรือ tests
- งานที่ยังไม่สำเร็จ: ไม่มี (งานบังคับครบทุกข้อ; ไม่ได้เปิดใช้ส่วนเสริม Gemini ซึ่งเป็นทางเลือก)

## ผลการทดสอบ

`python -m pytest -v` ผ่านครบ 51 tests (`============================= 51 passed in 12.62s =============================`). ภาพผลทดสอบอยู่ใน `screenshots/01_pytest.png`.

แผนภาพส่งงาน: `Lab02_Architecture_67160234.png`.

## ลำดับคำถามแบบรวมระบบ

1. UI ส่ง Student ID และคำถามไปยัง Intent Router ซึ่งจำแนกเป็น `integrated`.
2. Controller เรียก Schedule Service เพื่อดึงคาบเรียนของวันที่อ้างอิง และหาเวลาเลิกเรียนสุดท้าย (ตัวอย่างคือ 15:00).
3. Controller คำนวณช่วงค้นหา 2 ชั่วโมงโดยไม่เกิน 20:00 แล้วเรียก Room Service ผ่าน API Client.
4. Controller แสดงเวลาเรียนเสร็จ ช่วงเวลาที่ค้นหา และรายชื่อห้องว่างกลับไปยัง UI.

## คำถามจาก API exploration

**(ก)** Schedule Service รับ Student ID และวันที่ แล้วคืนข้อมูลนักศึกษาและตารางเรียน ส่วน Room Service รับวันที่กับเวลาเริ่ม/สิ้นสุด แล้วคืนห้องที่ไม่มีการจองซ้อนตลอดช่วงนั้น.

**(ข)** ต้องใช้ Schedule Service เพื่อหาเวลาเลิกเรียนก่อน แล้วนำเวลานั้นไปใช้ค้นหาห้องใน Room Service; แต่ละ service มีข้อมูลคนละประเภทและไม่รู้จักกัน.

## ปัญหาและวิธีแก้

บน Windows, pip อ่านคอมเมนต์ภาษาไทยใน `requirements.txt` ไม่ได้เมื่อใช้ system encoding แบบเดิม จึงเปลี่ยนคอมเมนต์ที่ไม่ใช่ข้อกำหนดของแพ็กเกจเป็น ASCII เพื่อให้ติดตั้งได้.

## ส่วนเสริม Gemini

ไม่ได้เปิดใช้ Gemini; Rule-Based Router เป็นโหมดหลักและผลทดสอบผ่านโดยไม่ต้องใช้ API key.