# DermaVision

## Overall Pipeline Lifecycle: อธิบายการออกแบบแลพสร้างทั้งระบบ (พร้อมไดอะแกรม) และเหตุผลที่ออกแบบและดำเนินการเช่นนั้น อภิปรายเกี่ยวกับ Goverance ของข้อมูลภายในระบบด้วย
> <img width="1000" height="800" alt="Workflow_Dermavison" src="https://github.com/user-attachments/assets/228ccbff-295a-4479-89bb-d5171f2b5486" />

## 🟩 1. Ingestion – การนำข้อมูลเข้าสู่ระบบ
### 1.1 Roboflow Dataset Ingestion (Offline Training Dataset)
> นักพัฒนาส่ง ZIP dataset จาก Local → API Gateway → Lambda → S3 (offline-raw)
> 
> เหตุผลที่ออกแบบแบบนี้
> * ใช้ Presigned URL เพื่ออัปโหลดไฟล์ใหญ่ได้ปลอดภัย
> * แยก offline dataset ออกจากรูปผู้ใช้จริง เพื่อความถูกต้องทาง Governance
> * ลดปัญหาความไม่สอดคล้องของข้อมูล (schema drift)
> 
### 1.2 Kaggle Product Dataset Ingestion (CSV)
> ...
> 
> เหตุผลที่ออกแบบแบบนี้
> * ...
> * ...
> * ...
> 
### 1.3 User Image Ingestion (Real-Time)
> ...
> 
> เหตุผลที่ออกแบบแบบนี้
> * ....
> * ...
> * 
## 🟧 2. Storage – การจัดเก็บแบบแบ่งโซน (Multi-Zone Storage Architecture)
🔹 Raw Zone
> * Offline dataset ZIP
> * User-uploaded images (original)
> 
> เก็บข้อมูลต้นฉบับ ตรวจสอบย้อนหลังได้
> 
🔹 Processed Zone
> * รูปที่ผ่าน preprocess (resize/normalize)
> * Manifest สำหรับเทรนโมเดล
> 
🔹 Curated/Serving Zone
> ...
> ...
> 
> * สอดคล้องกับการควบคุมคุณภาพ (Governance)
> * ลดปัญหาข้อมูลผิดรูปแบบ (schema drift)
> * รองรับการ versioning dataset 

## 🟨 3. Transformation – การแปลงข้อมูลและประมวลผล
### 3.1 Offline Transformation Workflow
> 1. offline-curator – Extract ZIP และตรวจเช็คโครงสร้าง
> 2. preprocess_images – ทำ resize / normalize
> 3. coco_to_rek_manifest – แปลง COCO → Rekognition manifest
> 4. validate_dataset – ตรวจสอบคุณภาพ dataset
> 
> เหตุผลที่ออกแบบแบบนี้
> * ต้องให้ dataset มีโครงสร้างสมบูรณ์ก่อน train → ลด noise และ bias
> * Manifest เป็น requirement ของ Amazon Rekognition Custom Labels
> 
### 3.2 Real-Time Transformation Workflow (User Phase)
> 1. 
> 2. 
> 3. 
> 4. 
> 
> เหตุผลที่ออกแบบแบบนี้
> * ...
> * ...
> 
## 🟪 4. Serving – ส่งผลลัพธ์ให้ผู้ใช้
> 
> 
> เหตุผลที่ออกแบบแบบนี้
> * ...
> * ...

## 🟥 5. Governance – การกำกับดูแลข้อมูล (Data Governance)
### 5.1 Data Lineage (ตรวจสอบเส้นทางของข้อมูลได้)
> 
### 5.2 Data Quality Checking
> 
### 5.3 Access Control (IAM)
> 
### 5.4 Logging & Monitoring
> 
### 5.5 Model Governance
> * เก็บเวอร์ชันของโมเดล (modelVersion) ทุกครั้งที่มีการ retrain
> * ถ้าโมเดลใหม่ accuracy ลดลง → rollback ได้ทันที
> * Manifest ช่วยระบุว่า train dataset ทำมาจากไฟล์ใด
> 

***

## Lessons Learned: อะไรที่ได้เรียนรู้ทางเทคนิคและการทำงานเป็นทีม การประเมินผลการดำเนินงานของกลุ่มในภาพรวมตั้งแต่ต้นจนจบ ปัญหาที่พบระหว่างดำเนินการและวิธีแก้ไขปัญหาที่ได้ดำเนินการไป
🧩 Technical
> * ได้เรียนรู้ถึงการจำกัดการอัปโหลดไฟล์ภาพว่าสามารถจำกัดได้โดยใช้ input id="file" type="file" accept=".jpg,.jpeg,.png,image/jpeg,image/png" class="hidden" 
> * และเพิ่มส่วนที่จะเช็คว่า ถ้าถูกประเภท ให้ทำงานต่อ แต่ถ้าผิดประเภท ให้แจ้งเตือนและลบค่าทิ้ง ใน if (allowedTypes.includes(file.type))
> * การทำงานควรอัปโหลดขึ้น git หรือ backup โดยระบุ versions ให้ชัดเจนเสมอ หากระบบขัดข้องจะสามารถกู้คืนได้ง่ายขึ้น

🤝 Teamwork
> * การช่วยเหลือกันและกันยามที่เพื่อนทำไม่ได้จะทำให้งานเสร็จไวขึ้น
> * 
***

## Impact & Next Steps: ระบบนี้ส่งมอบคุณประโยชน์ (value) อะไร ผลการทำงานของระบบ และประสิทธิภาพในการตอบโจทย์ value มากน้อยเพียงใด อธิบายอย่างเป็นระบบและมีหลักฐานรองรับ รวมถึงอภิปรายว่าสามารถต่อยอดอย่างไรต่อไปในอนาคต
