# 🐱 Cat Face Crop & Evaluate — คู่มือการใช้งาน

## 📦 ติดตั้ง Dependency

```bash
pip install ultralytics opencv-python numpy pandas
```

---

## 📁 โครงสร้างโฟลเดอร์ที่แนะนำ

```
project/
├── best.pt                  ← โมเดล YOLO ที่ train ไว้
├── cat_images/              ← ใส่รูปแมวที่ต้องการ crop ทั้งหมดไว้ที่นี่
│   ├── cat1.jpg
│   ├── cat2.jpg
│   └── ...
├── crop_cat_faces.py
├── evaluate_model.py
├── cropped_faces/           ← ผลลัพธ์ crop จะถูกบันทึกที่นี่ (สร้างอัตโนมัติ)
└── eval_results/            ← ผลลัพธ์ evaluate จะถูกบันทึกที่นี่ (สร้างอัตโนมัติ)
```

---

## 🪄 ขั้นตอนการใช้งาน

### 1. แก้ไข `TARGET_CLASS_NAMES` ก่อน

เปิดทั้งสองไฟล์ แล้วแก้ตรงนี้ให้ตรงกับชื่อ class ในโมเดลของคุณ:

```python
TARGET_CLASS_NAMES = {"cat_face"}  # แก้ให้ตรงกับ class ที่ train ไว้
```

> **ดูชื่อ class ของโมเดลได้โดย:**
> ```python
> from ultralytics import YOLO
> model = YOLO("best.pt")
> print(model.names)
> ```

---

### 2. Crop หน้าแมว

```bash
python crop_cat_faces.py \
  --model  best.pt \
  --source cat_images \
  --output cropped_faces \
  --conf   0.25 \
  --padding 10
```

| Parameter   | ค่าตั้งต้น     | คำอธิบาย                              |
|-------------|--------------|---------------------------------------|
| `--model`   | `best.pt`    | ที่อยู่ของไฟล์โมเดล                   |
| `--source`  | `cat_images` | โฟลเดอร์รูปแมว input                 |
| `--output`  | `cropped_faces` | โฟลเดอร์สำหรับเก็บผล crop           |
| `--conf`    | `0.25`       | ขีดต่ำสุด confidence (0.0–1.0)        |
| `--padding` | `10`         | พื้นที่เพิ่มรอบหน้าแมว (pixel)       |

---

### 3. ทดสอบความแม่นยำ

#### โหมด A: มี `dataset.yaml` (ได้ค่า mAP จริง — แนะนำ)

```bash
python evaluate_model.py \
  --mode  yaml \
  --model best.pt \
  --data  dataset.yaml \
  --output eval_results
```

#### โหมด B: ไม่มี label (ใช้โฟลเดอร์รูปภาพ)

```bash
python evaluate_model.py \
  --mode   folder \
  --model  best.pt \
  --source cat_images \
  --output eval_results \
  --conf   0.25
```

---

## 📊 การแปลผลลัพธ์

### โหมด A (yaml) — ค่า mAP@0.50

| ค่า mAP@0.50 | ความหมาย                  |
|-------------|---------------------------|
| ≥ 0.90      | 🏆 ดีเยี่ยม                |
| ≥ 0.75      | ✅ ดี                     |
| ≥ 0.60      | ⚠️ พอใช้ได้               |
| < 0.60      | ❌ ต้องปรับปรุงโมเดล       |

### โหมด B (folder) — Confidence & Detection Rate

| ค่า Confidence | ความหมาย                              |
|--------------|---------------------------------------|
| ≥ 0.80       | โมเดลมั่นใจสูง ผลน่าเชื่อถือมาก     |
| 0.60–0.80    | โมเดลค่อนข้างมั่นใจ                  |
| < 0.60       | อาจมี False Positive ควรตรวจสอบ      |

---

## 💡 Tips

- ถ้า **detection rate ต่ำ** → ลอง `--conf 0.1` เพื่อให้จับได้มากขึ้น
- ถ้า **crop เยอะเกินไป / เจอสิ่งที่ไม่ใช่หน้าแมว** → เพิ่ม `--conf 0.5` ขึ้น
- ชื่อไฟล์ crop จะมีรูปแบบ: `<ชื่อต้นฉบับ>_face00_conf0.92.jpg`
