## DermaVision

### Ingestion → Storage Flow

มีทั้งหมด 3 รูปแบบ

### รูปแบบที่ 1 : User Upload
**User Upload (Frontend):**
> * ผู้ใช้ทั่วไปเข้าหน้าเว็บที่โฮสต์บน Amazon S3 (Static Website Hosting) แล้วเลือกอัปโหลดรูปผิวหน้า

**API Gateway + Lambda Presigner:**
> * เมื่อผู้ใช้กดอัปโหลด ไฟล์จะถูกส่งคำขอผ่าน Amazon API Gateway ไปยัง AWS Lambda ซึ่งทำหน้าที่ตรวจสอบความถูกต้องของไฟล์ (เช่น ประเภทไฟล์, ขนาด) และสร้าง Presigned URL เพื่อให้อัปโหลดไปยัง S3 ได้อย่างปลอดภัย

**Storage Layer (Amazon S3):**
> * ไฟล์ภาพที่ผู้ใช้อัปโหลดจะถูกจัดเก็บลงใน Amazon S3 โดยตรง ปัจจุบันยังไม่มีการบันทึก metadata เพิ่มเติม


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

เวลา frontend (localhost หรือเว็บบน S3) เรียก API Gateway อาจโดน CORS block
> * วิธีแก้คือ กำหนด CORS_ORIGIN ไว้ใน Lambda (ผ่าน ENV) และตั้งค่า CORS ใน API Gateway และ S3 ให้ตรงกับ origin ของเว็บ

ไม่มีสิทธิ์ในการจัดการ IAM Role
> * ไม่สามารถแก้สิทธิ์ IAM Role ได้เนื่องจากไม่มีสิทธิ์แก้ไข

ไม่สามารถอัพโหลดภาพผ่านเว็บไซต์ได้
> * enable CORS method get API ที่เราสร้างด้วย

Boto3 library อัพขึ้น Lammbda ไม่ได้
> * ใช้ boto3 บน lambda ไม่ได้ ซึ่งจากการค้นคว้าสามารถแก้โดยการ import boto3 ใส่ไฟล์ zip และอัพขึ้นบน lambda ทว่าปัญหาต่อมาคือข้อจำกัดการอัพโหลดไฟล์ที่อัพได้สูงสุด 50 MB และอัพได้ไฟล์เดียวเท่านั้น


***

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

