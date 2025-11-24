# DermaVision

## Overall Pipeline Lifecycle: อธิบายการออกแบบแลพสร้างทั้งระบบ (พร้อมไดอะแกรม) และเหตุผลที่ออกแบบและดำเนินการเช่นนั้น อภิปรายเกี่ยวกับ Goverance ของข้อมูลภายในระบบด้วย
> <img width="700" height="700" alt="Workflow_Dermavison (2)" src="https://github.com/user-attachments/assets/41a78b02-0cb6-4bde-b7c0-2b1e81312d30" />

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
> นักพัฒนาดึงข้อมูลสินค้า (Product Metadata) จาก Kaggle Dataset ที่เลือกไว้ผ่าน API ด้วย Lambda เพียงครั้งเดียว โดย Lambda จะเรียก API → ดึงไฟล์ CSV → อัปโหลดไปเก็บใน S3 bucket product-csv เพื่อใช้เป็นแหล่งข้อมูลอ้างอิงกลางของระบบ
> 
> เหตุผลที่ออกแบบแบบนี้
> * ชุดข้อมูลสินค้าใน Kaggle เป็นข้อมูลออฟไลน์ที่ค่อนข้าง นิ่ง และไม่เปลี่ยนบ่อย จึงเพียงพอที่จะดึงเข้าระบบแบบ one-time ingestion 
> * ใช้ Lambda ทำให้ขั้นตอนดึงข้อมูลทำได้ง่าย ดูแลรักษาน้อย และจ่ายตามการใช้งานจริง
> * การเก็บข้อมูลในรูป CSV บน S3 (product-csv) ทำให้ pipeline อื่น ๆ (เช่น ขั้นตอน Mapping ผลวิเคราะห์ผิวกับสินค้า) สามารถอ่านข้อมูลได้สะดวก มีจุดศูนย์กลางของข้อมูลเดียวกัน
> * การจำกัดให้ดึงข้อมูลเพียงครั้งเดียวช่วยควบคุม ความซับซ้อนของระบบและ Governance ไม่ต้องจัดการเวอร์ชันข้อมูลหรือการ sync กับแหล่งภายนอกตลอดเวลา ซึ่งเกินขอบเขตของโปรเจกต์นี้ 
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
> * ไฟล์ CSV ดิบจาก Kaggle (product-csv) ที่ยังไม่ได้ผ่านการ clean
> 
🔹 Processed Zone
> * รูปที่ผ่าน preprocess (resize/normalize)
> * Manifest สำหรับเทรนโมเดล
> * ไฟล์ product_cleaned.csv (หลังจากทำ Data Cleaning + Normalization)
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
### 3.3 Product Catalog Transformation Workflow
> 1. โหลด Dataset จาก S3 แล้วนำมาตรวจสอบโครงสร้างเบื้องต้นก่อนใช้งาน
> 2. ปรับคุณภาพข้อมูล (Data Cleaning + Normalization) ทำความสะอาดข้อมูล เช่น ลบข้อมูลซ้ำ เติมข้อมูลที่หายไป แก้รูปแบบตัวอักษร และจัดหมวดหมู่ให้เป็นมาตรฐาน เพื่อให้สินค้าทุกตัวมีรูปแบบข้อมูลที่คงที่และนำไปใช้งานต่อได้ง่าย
> 3. จัดรูปแบบข้อมูลให้พร้อมใช้งาน (Processed Dataset) แปลงฟิลด์สำคัญให้อยู่ในรูปแบบเดียวกัน เช่น ประเภทผิว (skin_type), หมวดหมู่สินค้า, ส่วนผสม (ingredients) จากนั้นส่งออกเป็นไฟล์ product_cleaned.csv และเก็บใน S3 bucket product-clean-csv สำหรับประมวลผล (Processed Zone)
>
> เหตุผลที่ออกแบบแบบนี้
> * ลดความยุ่งยากและความซับซ้อนของข้อมูล เพราะข้อมูลจาก Kaggle มักมีความหลากหลาย ไม่เป็นมาตรฐาน จึงต้องฃ Clean และ Normalize ก่อนใช้งานจริง
> * ยืดหยุ่นต่อการปรับปรุงในอนาคต หากต้องอัปเดตข้อมูลหรือเพิ่มหมวดหมู่ สามารถแก้เฉพาะขั้นตอน Processed ได้โดยไม่กระทบระบบวิเคราะห์ผิวหน้า
> * ใช้ Google Colab เพื่อทำ Data Cleaning & Normalization ได้อย่างยืดหยุ่นและประหยัดต้นทุน
> * ส่งออกไฟล์ product_cleaned.csv กลับไปยัง S3 bucket product-clean-csv เพื่อให้ระบบอื่นใช้งานได้ทันที
>
## 🟪 4. Serving – ส่งผลลัพธ์ให้ผู้ใช้
> หลังจากระบบทำงานผ่านขั้นตอน Ingestion → Transformation → Analysis แล้ว ผลลัพธ์ทั้งหมดจะถูกจัดเตรียมและนำส่งให้ผู้ใช้ในรูปแบบที่พร้อมใช้งานทันที โดยมีสถาปัตยกรรมการให้บริการผลลัพธ์ (Serving Layer) ดังนี้
> 1. ประมวลผลผลลัพธ์จาก Rekognition
> * Lambda ที่ทำหน้าที่วิเคราะห์ภาพจะดึงผลลัพธ์ Custom Labels จาก Rekognition
> * ข้อมูลจะถูกจัดรูปแบบให้อยู่ในโครงสร้าง JSON ที่เข้าใจง่าย รวมถึงคะแนนแต่ละคลาส และประเภทปัญหาผิวที่ระบบตรวจพบ
> *
> 2. การทำงานอัตโนมัติด้วย S3 Event Notifications (S3 Triggers)
> * ระบบไม่ได้ทำงานแบบ Request-Response ปกติ (ที่ต้องรอ Server ตอบกลับ) แต่ใช้ S3 Trigger เป็นตัวขับเคลื่อน
> * ทันทีที่รูปภาพถูกอัปโหลดลงใน S3 Bucket (โฟลเดอร์ `uploads/`) ระบบจะส่งสัญญาณ (Event Notification) ไป "ปลุก" AWS Lambda ให้ตื่นขึ้นมาทำงานทันทีโดยอัตโนมัติ
> * กระบวนการนี้เปรียบเสมือน "S3 เรียก Lambda" ให้ทำงานเฉพาะเมื่อมีข้อมูลใหม่เข้ามาเท่านั้น (On-demand)
>
> 3. การจับคู่สินค้าแบบอัจฉริยะ Product Mapping (Logic & Retrieval)
> * Lambda ทำหน้าที่เป็น "ตัวกลาง" ในการรับผลลัพธ์ Labels (ปัญหาผิว เช่น Acne, Wrinkles) จาก Amazon Rekognition
> * จากนั้น Lambda จะนำ Labels ที่ได้ ไปค้นหา (Query/Scan) สินค้าที่เหมาะสมใน DynamoDB (Product Catalog)
> * ใช้ Logic การจับคู่ Tags (เช่น ถ้าเจอ `Acne` ให้ดึงสินค้าที่มี Tag `Oily-Skin` หรือ `Treatment`) และทำการสุ่มเลือกสินค้า (Random Selection) เพื่อให้คำแนะนำมีความหลากหลายและไม่ซ้ำซาก
>
> 4. การส่งออกผลลัพธ์แบบ Asynchronous (S3-to-S3 Workflow)
> * เมื่อประมวลผลเสร็จ Lambda จะไม่ส่งค่ากลับไปที่ Browser โดยตรง แต่จะทำการ "สร้างไฟล์ผลลัพธ์ใหม่" (JSON File)
> * ไฟล์นี้จะถูกบันทึกลงใน S3 Bucket เดียวกัน **แต่เปลี่ยนโฟลเดอร์** ไปที่ `recommendations/` และตั้งชื่อไฟล์ต่อท้ายด้วย `_final.json` 
> * วิธีนี้ช่วยแยกข้อมูลดิบ (Raw Image) กับข้อมูลผลลัพธ์ (Processed Data) ออกจากกันอย่างชัดเจน และป้องกันปัญหา Infinite Loop ของ Trigger
> 
> 5. การแสดงผลแบบ Real-time Polling
> * ฝั่งหน้าเว็บไซต์ (Frontend) จะใช้วิธี **Polling Mechanism** คือการส่งคำสั่งไปตรวจสอบที่ S3 โฟลเดอร์ `recommendations/` เป็นระยะๆ (ทุก 2-3 วินาที)
> * ทันทีที่ไฟล์ JSON ผลลัพธ์ปรากฏขึ้น JavaScript จะดึงข้อมูลนั้นมาแสดงผลเป็นการ์ดสินค้า รูปภาพ ราคา และส่วนผสม บนหน้าจอทันที ผ่านการอนุญาตสิทธิ์แบบ CORS
> * 
> เหตุผลที่ออกแบบแบบนี้
> * เพื่อให้ผู้ใช้ “เห็นผลทันทีหลังอัปโหลดภาพ” ตาม UX ที่ต้องการ
> * การ Map สินค้าถูกแยกออกจากขั้นตอน ML ทำให้ปรับปรุง Product Catalog ได้โดยไม่ต้อง retrain โมเดล
> * การใช้ JSON เป็นรูปแบบผลลัพธ์มาตรฐานช่วยให้ระบบ front-end เรียกใช้งานได้ง่าย
> * ออกแบบแบบ serverless ทำให้รองรับผู้ใช้จำนวนมากในต้นทุนที่ต่ำ
> * แยกส่วนอัปโหลดและส่วนประมวลผลออกจากกัน ทำให้ระบบมีความเสถียรสูง หากส่วนไหนพังจะไม่ดึงระบบอื่นล่มไปด้วย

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
> * การแลกเปลี่ยนความรู้ระหว่างสมาชิกที่มีความถนัดต่างกัน ช่วยให้แก้ปัญหาเชิงเทคนิคที่ซับซ้อน
***

## Impact & Next Steps: ระบบนี้ส่งมอบคุณประโยชน์ (value) อะไร ผลการทำงานของระบบ และประสิทธิภาพในการตอบโจทย์ value มากน้อยเพียงใด อธิบายอย่างเป็นระบบและมีหลักฐานรองรับ รวมถึงอภิปรายว่าสามารถต่อยอดอย่างไรต่อไปในอนาคต
