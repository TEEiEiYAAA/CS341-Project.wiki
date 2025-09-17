# DermaVision

## Ingestion → Storage Flow

มีทั้งหมด 3 รูปแบบ

### รูปแบบที่ 1 : User Upload (Online ingestion สำหรับการใช้งานจริง – อัปโหลดรูปผิวหน้า)
> * User Upload (Frontend):  ผู้ใช้ทั่วไปเข้าหน้าเว็บที่โฮสต์บน Amazon S3 (Static Website Hosting) แล้วเลือกอัปโหลดรูปผิวหน้า
> * API Gateway + Lambda Presigner: เมื่อผู้ใช้กดอัปโหลด ไฟล์จะถูกส่งคำขอผ่าน Amazon API Gateway ไปยัง AWS Lambda ซึ่งทำหน้าที่ตรวจสอบความถูกต้องของไฟล์ (เช่น ประเภทไฟล์, ขนาด) และสร้าง Presigned URL เพื่อให้อัปโหลดไปยัง S3 ได้อย่างปลอดภัย
> * Storage Layer (Amazon S3): ไฟล์ภาพที่ผู้ใช้อัปโหลดจะถูกจัดเก็บลงใน Amazon S3 โดยตรง ปัจจุบันยังไม่มีการบันทึก metadata เพิ่มเติม

**คำอธิบายเพิ่มเติม:**
> * ต้องรองรับ ผู้ใช้จริงแบบ real-time → จึงใช้ API Gateway + Lambda Presigner ให้ผู้ใช้อัปโหลดไฟล์ได้อย่างปลอดภัยโดยไม่ต้องเปิดสิทธิ์ public ให้ S3 โดยตรง
> * เลือกใช้ Presigned URL เพื่อลดภาระ Lambda (ไม่ต้องรับไฟล์ใหญ่ ๆ ตรง ๆ) → ผู้ใช้ upload เข้าสู่ S3 โดยตรง ประหยัดทั้ง ค่าใช้จ่ายและ latency
> * เก็บข้อมูลไว้ใน S3 เพราะเป็น storage ที่ทนทาน ราคาถูก และ integrate กับ event-driven pipeline ได้ง่าย (เช่น trigger Lambda preprocessing)

### รูปแบบที่ 2 : Product Catalog (Batch ingestion รายเดือนด้วย Bash)
> * Data Source (ไฟล์ผลิตภัณฑ์): ข้อมูลผลิตภัณฑ์ถูกนำเข้ามาจากไฟล์ CSV/JSON ที่ได้จาก Partner(Gosoft) เดือนละครั้ง
> * Storage Layer (Amazon S3): ไฟล์ต้นฉบับทั้งหมดจะถูกเก็บใน Amazon S3 (raw zone) เพื่อเก็บเป็นหลักฐานและใช้ตรวจสอบย้อนหลังได้
> * Processing & Database (Curate/Upsert): ใช้สคริปต์ Bash + AWS CLI/Python เพื่อนำเข้าข้อมูล (batch ingestion) แล้วทำการ curate หรือ upsert ลง Amazon DynamoDB เพื่อเตรียมข้อมูลสำหรับใช้ในระบบแนะนำสินค้า
> * Usage (Recommendation Mapping): ข้อมูลชุดนี้ไม่ได้ใช้สำหรับการ Train โมเดล แต่จะถูกนำมาใช้ในขั้นตอนหลังโมเดลวิเคราะห์สภาพผิว เพื่อ Mapping ปัญหาผิว → แนะนำผลิตภัณฑ์ที่เหมาะสม

**คำอธิบายเพิ่มเติม:**
> * ข้อมูลสินค้าเปลี่ยนแปลงตามรอบเวลา (รายเดือน/รายสัปดาห์) → จึงเหมาะกับ Batch ingestion มากกว่า Online ingestion
> * ใช้ Bash script / AWS CLI เพราะการโหลดไฟล์ CSV/JSON จำนวนมากในคราวเดียวทำได้ง่าย ประหยัด และ reproducible (ซ้ำได้เหมือนเดิม)
> * เก็บไฟล์ต้นฉบับใน S3 (raw zone) เพื่อรักษาความถูกต้อง สามารถ audit หรือย้อนตรวจสอบได้ถ้ามี error
> * จากนั้นทำ Curate/Upsert ลง DynamoDB เพื่อให้ระบบ Recommendation ใช้งาน product catalog ได้รวดเร็ว (query/search ได้ง่าย)
> * การออกแบบ ingestion แยกออกมาเพราะ product catalog เป็น external data ไม่ได้เกิดจากผู้ใช้ และไม่ได้ใช้ train model โดยตรง → จึงจัดการเป็น pipeline อิสระ

### รูปแบบที่ 3 : Dataset (Offline ingestion สำหรับ Training)
> * Data Source (Dataset ที่มีอยู่แล้ว): ใช้ Face Skin Problem Dataset ที่มีการ annotate ไว้แล้ว ประมาณ 1,130 รูป
> * Storage Layer (Amazon S3): เก็บ dataset ทั้งหมดไว้ใน Amazon S3 เพื่อใช้เป็นแหล่งข้อมูลกลาง รองรับการเข้าถึงสำหรับงาน Training / Research ในอนาคต
> * Usage (Training Pipeline): Dataset นี้จะถูกนำไปใช้ทำ Data Transformation และใช้ในการ Train โมเดล ใน checkpoint ถัดไป 

**คำอธิบายเพิ่มเติม:**
> * Dataset ที่มีอยู่แล้ว (annotated) เป็นข้อมูล คงที่ ไม่เปลี่ยนแปลง จึงไม่จำเป็นต้องทำระบบ ingestion ซับซ้อน → แค่เก็บใน S3 ก็เพียงพอ
> * การเก็บไว้ใน S3 ช่วยให้สามารถเข้าถึงได้ง่ายจากหลาย service โดยไม่ต้องย้ายข้อมูลหลายที่
> * แยกออกจาก Production ingestion เพราะข้อมูล training ไม่ควรปนกับข้อมูลจริงของผู้ใช้ → ป้องกันความสับสนและรักษาความปลอดภัยของข้อมูลผู้ใช้จริง
> * ใช้ Offline ingestion เพราะไม่ต้องการ real-time update — ข้อมูล training จะเปลี่ยนแปลงช้าหรือไม่เปลี่ยนเลย

***

## ผลการศึกษาสำรวจข้อมูลที่จัดเก็บ (EDA)

### 1. Offline Training Data

ภาพรวม:
> * Dataset: Face Skin Problem Dataset
> * มีจำนวน 1,130 ภาพ ที่มีการ annotate labek แล้ว
> * ปัญหาผิวหลัก เช่น สิว (Acne), รอยแดง (Redness), ความหมองคล้ำ (Dark spots)

การกระจายข้อมูล (Distribution):
> * ประเภทสภาพผิวหน้า มีทั้งหมด 10 ประเภท: Acne, Blackheads, Dark-Spots, Dry-Skin, Englarged-Pores, Eyebags, Oily-Skin, Skin-Redness, Whiteheads, Wrinkles

คุณภาพข้อมูล:
> * ไม่มีข้อมูลซ้ำซ้อน (duplicate)

Insight:
> * Dataset มี class imbalance → ต้องใช้วิธี balance (เช่น augmentation หรือ oversampling)
> * เหมาะใช้สำหรับ train baseline model แต่ถ้าอยากให้โมเดล generalize ต้องเสริมข้อมูลจาก demographic ที่หลากหลายขึ้น


### 2. Online Ingestion Data

ภาพรวม:
> * Dateset: User Upload
> * ข้อมูลเป็น รูปภาพจริงจากผู้ใช้ ที่อัปโหลดเข้ามาผ่านระบบหน้าเว็บ (S3 Static Website + API Gateway + Lambda Presigner → S3)
> * แต่ละไฟล์จะเก็บลง S3 โดยตรง 

คุณสมบัติข้อมูล:
> * ประเภทไฟล์ที่รองรับ: .jpg, .jpeg, .png
> * ขนาดไฟล์เฉลี่ย: 200KB – 2MB

คุณภาพข้อมูล:
> * มีความหลากหลายสูง เช่น แสง, มุมกล้อง, ความละเอียดของรูป เป็นต้น

Insight:
> * เป็น ข้อมูลจริง (real-world data) ที่สะท้อนพฤติกรรมผู้ใช้ → มีค่าต่อการพัฒนาและปรับปรุงโมเดล
> * จำเป็นต้องมีขั้นตอน validation + cleaning เพื่อให้ได้ข้อมูลคุณภาพสูง


### 3. Product Catalog

ภาพรวม:
> * Dataset: Sephora Skincare Ingredients 
> * มีผลิตภัณฑ์สกินแคร์กว่า 1,400 รายการ พร้อม ingredients, brand, price, rating และ skin type ที่เหมาะสม
> * มีประเภทผลิตภัณฑ์ เช่น Moisturizer, Cleanser, Face mask, Treatment, Eye cream, Sun protection


การกระจายข้อมูล  (Distribution):
> * ประเภทไฟล์ที่รองรับ: .jpg, .jpeg, .png
> * ขนาดไฟล์เฉลี่ย: 200KB – 2MB

คุณภาพข้อมูล:
> * พบ missing values บางส่วน เช่น ingredients หรือ skin type
> * ingredients เขียนไม่เป็นมาตรฐาน (เช่น ตัวพิมพ์ใหญ่/เล็ก, คั่นด้วย comma/semicolon)

Insight:
> * ราคาไม่สัมพันธ์กับ rating โดยตรง → สินค้าแพงไม่ได้แปลว่ามีรีวิวดีเสมอไป
> * ingredient บางตัว (เช่น Hyaluronic Acid) พบซ้ำบ่อยในผลิตภัณฑ์สำหรับผิวแห้ง
> * Dataset นี้มีศักยภาพสูงในการใช้ทำ Recommendation Engine โดย mapping จากปัญหาผิว → ingredients → ผลิตภัณฑ์ที่เหมาะสม

***

### Challenges & Solution ปัญหาที่พบระหว่างทำ พร้อมวิธีแก้ไข
#### **Challenge 1: การอัปโหลดไฟล์ Dataset**
**ปัญหา**: บางครั้งไม่สามารถทำการนำข้อมูลเข้าได้เพราะพยายามอัปผ่าน HTTP ธรรมดา หรือในกรณีของเรา ต้องจัดการไฟล์ ZIP ให้อัตโนมัติ ไม่อยากทำแบบ manual
**วิธีแก้**: ใช้ Presigned URL ผ่าน HTTPS ที่ออกโดย Lambda Presigner เพื่อความปลอดภัย และเสริมด้วย Lambda notify-curator และ offline-curator เพื่อ automate การแตกไฟล์ dataset
#### **Challenge 2: การ Trigger Lambda อัตโนมัติ
**ปัญหา**: ใน Lab environment ไม่สามารถใช้ S3 Event Notification เพื่อเรียก Lambda ได้
**วิธีแก้**: ใช้ Amazon EventBridge หรือ API notify-upload ในการเรียก Lambda offline-curator แทน เพื่อให้ pipeline ทำงานอัตโนมัติ
#### **Challenge 3: ปัญหา CORS เมื่อ Frontend เรียก API
**ปัญหา**: เวลา frontend (localhost หรือเว็บที่โฮสต์บน S3) เรียก API Gateway มักโดน block เนื่องจาก CORS
**วิธีแก้**: กำหนด CORS_ORIGIN เป็น Environment Variable ใน Lambda และตั้งค่า CORS ทั้งใน API Gateway และ S3 ให้ตรงกับ origin ของเว็บ
#### **Challenge 4: การจัดการสิทธิ์ IAM Role
**ปัญหา**: ไม่มีสิทธิ์แก้ไข IAM Role ในบาง environment ทำให้ไม่สามารถเพิ่ม permission ได้เอง
**วิธีแก้**: ต้องใช้ role/policy ที่อาจารย์หรือ admin จัดเตรียมให้ และปรับ pipeline ให้ทำงานอยู่ภายในสิทธิ์ที่มี
#### **Challenge 5: Upload ผ่านเว็บไซต์ไม่สำเร็จ
**ปัญหา**: ไม่สามารถอัปโหลดภาพผ่าน Web UI ได้ในตอนแรก เพราะ API Gateway ไม่รองรับ CORS ใน method GET/POST
**วิธีแก้**: เปิดใช้งาน CORS บน API Gateway และ S3 ให้ถูกต้อง ทำให้ผู้ใช้สามารถอัปโหลดภาพผ่านเว็บได้
#### **Challenge 6: Library Dependency บน Lambda
**ปัญหา**: บางครั้งไม่สามารถใช้ boto3 หรือ library อื่น ๆ บน Lambda ได้ โดยเฉพาะเมื่อ deploy ผ่าน ZIP package ที่มีขนาดเกิน 50 MB
**วิธีแก้**: ใช้วิธี import library แบบ Layer ของ Lambda แทนการแพ็กใส่ ZIP ตรง ๆ หรือย้ายไปใช้ container image ถ้าขนาดใหญ่เกิน
#### **Challenge 7: Data Quality Issues (ใน pipeline จริง)
**ปัญหา**: มีโอกาสเจอไฟล์ซ้ำ (duplicate), ไฟล์เสีย (bad record) หรือ schema ของ annotation ไม่ตรง (schema drift)
**วิธีแก้**: ออกแบบ offline-curator ให้ตรวจสอบและเคลื่อนย้ายไฟล์ที่มีปัญหาไปที่ _failed/ เพื่อสืบภายหลัง และใช้ metadata/tagging เพื่อกันซ้ำ
***

### แผนดำเนินขั้นต่อไป ในส่วน Transformation phase
Preprocessing รูปภาพ
> * Resize รูปให้ขนาดมาตรฐาน (เช่น 224x224)
> * Data Augmentation (flip, rotate, brightness adjust) เพื่อเพิ่มความหลากหลาย

Labeling Dataset
> * จัดกลุ่มตามปัญหาผิว: Acne, Blackheads, Dark-Spots, Dry-Skin, Englarged-Pores, Eyebags, Oily-Skin, Skin-Redness, Whiteheads, และ Wrinkles
> * เชื่อม label กับ mock database ของผลิตภัณฑ์ที่เกี่ยวข้อง เพื่อเตรียมระบบแนะนำสินค้า

Train AI Model รุ่นแรก
> * ใช้ Amazon Rekognition Custom Labels
> * ฝึกโมเดลเพื่อทำ object detection / multi-label classification ของปัญหาผิว

Rule-based Recommendation Mapping
> * เช่น: ถ้าพบ oily → แนะนำผลิตภัณฑ์ A, B
> * ถ้าพบ wrinkle → แนะนำ anti-aging cream, sunscreen
> * Rule-based mapping จะเป็น baseline ก่อนที่จะพัฒนา recommendation engine ที่ซับซ้อนกว่า

เตรียม Pipeline สำหรับ Model Training
> * แยก ingestion (raw) → preprocessing (clean, normalize) → training dataset
> * บันทึกผลการเทรน + metrics (accuracy, F1 score) เพื่อใช้วัดความสำเร็จ

**Insight**
<img alt="image" src="https://github.com/user-attachments/assets/3f6c5003-22b5-480a-bbe6-3a7584c3154d" />

