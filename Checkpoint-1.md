## DermaVision

### Ingestion → Storage Flow

มีทั้งหมด 3 รูปแบบ

### รูปแบบที่ 1 : User Upload
**User Upload:** 
> * ผู้ใช้ถ่ายภาพ → อัปโหลดผ่าน Frontend (Web/Mobile App)

**Request Handling:** 
> API Gateway:
> * รับ request จากผู้ใช้ที่อัปโหลดผ่าน Frontend (Web/Mobile App)

> Lambda: 
> * ประมวลผล Request ที่ส่งมาจาก API Gateway
> * ตรวจสอบไฟล์ (ประเภทไฟล์, ขนาดไฟล์, ความสมบูรณ์ของไฟล์)
> * บันทึก metadata (ชื่อไฟล์, user_id, timestamp) //Not sure we can do it right now
> * สร้าง Presigned URL สำหรับอัปโหลดไปยัง S3 โดยตรง
> * ตอบกลับผลลัพธ์(Success/Error) กลับไปยังหน้า Frontend

**Storage Layer:**
> * Amazon S3 → เก็บไฟล์ภาพต้นฉบับ

**Notification & Monitoring:**
> * Amazon SNS → Trigger event ไปยัง Lambda (เช่น สำหรับ preprocessing)
> * CloudWatch Logs/Metrics → ตรวจสอบความสำเร็จ/ความผิดพลาดในการ ingestion

**คำอธิบายเพิ่มเติม:**
> * Scalability: S3 รองรับไฟล์จำนวนมากและหลากหลายขนาด
> * Separation of Concerns: แยกไฟล์ (S3) ออกจาก metadata (DynamoDB) → query ง่ายขึ้น
> * Automation: ใช้ SNS + Lambda ทำงานอัตโนมัติ
> * Security: API Gateway + IAM roles จำกัดสิทธิ์การเข้าถึง

***

### ผลการศึกษาสำรวจข้อมูลที่จัดเก็บ EDA

**ไฟล์ผิวหน้าที่ผู้ใช้อัปโหลด**

**Metadata ที่บันทึกในฐานข้อมูล**

**การตรวจสอบภาพ**
> * ขนาดไฟล์: น้อยกว่า 5MB
> * ความละเอียดภาพ: มากกว่า 864 x 480 พิกเซล

**สำรวจ Metadata**
> * user_id → ไม่มี missing (ครบถ้วน)
> * timestamp → มีการอัปโหลดสูงสุดช่วงเย็น (18.00–22.00)
> * skin_condition_label (จากการกรอกเอง/annotated)

***

### Challenges & Solution ปัญหาที่พบระหว่างทำ พร้อมวิธีแก้ไข

ไม่สามารถทำการนำข้อมูลเข้าได้เพราะไปใช้ http 
> * แก้โดยเปลี่ยนไปใช้ redshift

CORS: frontend (localhost / S3 website) เรียก API Gateway แล้วเจอ block 
> * แก้โดยเพิ่ม CORS_ORIGIN เป็น ENV ใน Lambda + ตั้งค่า CORS ที่ API Gateway, S3 ให้ตรง origin เว็บ


### แผนดำเนินขั้นต่อไป ในส่วน transformation phase
Preprocessing รูปภาพ
> * Resize รูปให้ขนาดมาตรฐาน (เช่น 224x224)
> * Normalize ค่า pixel (0–1 หรือ -1–1)
> * Data Augmentation (flip, rotate, brightness adjust) เพื่อเพิ่มความหลากหลาย

Labeling Dataset
> * จัดกลุ่มตามปัญหาผิว: oily, dry, wrinkle, dark spots, acne, redness, pore size ฯลฯ
> * เชื่อมกับ mock database ของผลิตภัณฑ์ที่เกี่ยวข้อง

Train AI Model รุ่นแรก
> * ใช้ CNN/Transfer Learning (ResNet, MobileNet)
> * Classification: multi-class หรือ multi-label (บางคนมีหลายปัญหาพร้อมกัน)

Rule-based Recommendation Mapping
> * เช่น: ถ้าพบ oily → แนะนำผลิตภัณฑ์ A, B
> * ถ้าพบ wrinkle → แนะนำ anti-aging cream, sunscreen
> * Rule-based mapping จะเป็น baseline ก่อนที่จะพัฒนา recommendation engine ที่ซับซ้อนกว่า

เตรียม Pipeline สำหรับ Model Training
> * แยก ingestion (raw) → preprocessing (clean, normalize) → training dataset
> * บันทึกผลการเทรน + metrics (accuracy, F1 score) เพื่อใช้วัดความสำเร็จ

