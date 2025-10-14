# DermaVision

## Transformation & Serving

### อธิบายการออกแบบ และสร้าง workflow ของส่วน Transformation

หลังจากดำเนินการ Ingestion เสร็จใน Checkpoint #1 ทีมได้เข้าสู่ขั้นตอน Transformation เพื่อแปลง Offline Dataset จาก Roboflow ให้อยู่ในรูปแบบที่พร้อมใช้งานกับ Amazon Rekognition Custom Labels โดยมุ่งเน้นให้ pipeline มีความอัตโนมัติ ตรวจสอบได้ และสามารถนำกลับมาใช้ซ้ำได้ในอนาคต

### รูปแบบที่ 1 : Offline Dataset
โครงสร้าง Workflow

1. Lambda: offline-curator
> * รับ ZIP ของ dataset และแตกออกเป็น raw/images/ และ raw/annotations/coco.json
> * ตรวจสอบว่าโครงสร้างไฟล์ถูกต้องก่อนส่งต่อไปขั้นถัดไป

2. Lambda: preprocess-images
> * อ่านภาพจาก raw/images/ แล้วทำการ resize เป็น 640×640, convert เป็น RGB, และรีเนมชื่อไฟล์ให้อยู่ในรูปแบบมาตรฐาน
> * บันทึกผลไว้ที่ preprocessed/images/ และสร้าง _READY flag เพื่อบอกว่าขั้นนี้เสร็จสมบูรณ์

3. Lambda: coco-to-rek-manifest
> * ตรวจจับ _READY แล้วเริ่มการแปลงจาก coco.json → train.manifest และ val.manifest
> * ใช้กลยุทธ์ matching ชื่อไฟล์ 3 ชั้น (hash → normalize → fuzzy match) เพื่อให้แม่นยำสูงสุด
> * ปรับ bounding box ไม่ให้ออกนอกภาพและเก็บ metadata ตรงตามสเปกของ Rekognition
> * เขียน labels.txt และ labels.json เพื่อช่วยให้สามารถตรวจสอบ class ที่ไปแสดงใน Rekognition Console
> * เรียก Lambda validate-dataset หลังจากสร้าง manifest สำเร็จ

4. Lambda: validate-dataset
> * ตรวจสอบโครงสร้าง manifest, ความถูกต้องของ path, การซ้ำซ้อนของ id และความครบถ้วนของไฟล์
> * สร้างไฟล์รายงาน validation_report.json เพื่อยืนยันว่าข้อมูลพร้อมใช้งาน

เหตุผลในการออกแบบเช่นนี้
> * แยกขั้นตอนการทำงาน (Separation of Concerns): เพื่อให้แต่ละ Lambda รับผิดชอบงานเฉพาะด้าน และสามารถ debug/รันซ้ำเฉพาะส่วนได้
> * ใช้ _READY Flag: เพื่อป้องกัน race condition ที่ manifest จะรันก่อน preprocess เสร็จ
> * ใช้ JSON Lines manifest: เพื่อให้ Rekognition อ่านข้อมูลได้ตรงและประมวลผลแบบ parallel ได้รวดเร็ว
> * จัดเก็บข้อมูลแบบ Layered (raw → preprocessed → manifest): เพื่อรักษา lineage ของข้อมูล สามารถย้อนกลับหรือเพิ่มขั้นตอนใหม่ได้ง่ายในอนาคต
> * ใช้ Pillow Layer แยกต่างหาก: เพื่อให้ Lambda สามารถประมวลผลภาพได้โดยไม่ต้อง build library ใหม่ทุกครั้ง
> * Letterbox Resize (640×640): เพื่อให้ bounding box จาก COCO ไม่บิดเบี้ยวและขนาดภาพคงมาตรฐานเดียวกัน

### รูปแบบที่ 2 : User Upload 
โครงสร้าง Workflow

1. index.html
> * มีการสร้าง index.html ที่เอาไว้ใช้สำหรับอัพโหลดรูปของผู้ใช้

2. API Gateway
> * มีการทำการขออนุญาตไปยัง API Gateway เพื่ออัปโหลดภาพ และมีการแนบข้อมูลอย่างชื่อไฟล์(fileName)และประเภทไฟล์(fileType)

3. lambda_presigner.py --ส่งไปที่--> S3 bucket/uploads/
> * โดย lambda_presigner.py จะได้รับข้อมูลจาก API Gateway ซึ่งไฟล์ py นี้จะทำสร้าง Presigned URL ชั่วคราวที่มี certificate ที่อนุญาตให้อัพขึ้น S3 ซึ่งมีการระบุไว้ว่าเก็บที่ /uploads/ ซึ่งตัว lambda นี้ก็จะมีการเชื่อมกับ S3
> * เมื่อ JavaScript ได้รับ Presigned URL กลับมาแล้วก็จะใช้ URL นี้ในการอัปโหลดไฟล์รูปภาพจากผู้ใช้ไปยัง S3

4. analyze_skin.py --ส่งไปยัง--> Rekognition Model
> * หลังอัปขึ้น S3 จะมีการตั้งค่าให้ trigger Lambda functionเมื่อมีไฟล์อัพขึ้นโฟลเดอร์ ซึ่งอยู่ใน analyze_skin.py และตัว analyze_skin.py จะอ่านภาพจาก /uploads/ แล้วส่งไปยัง Rekognition Model เพื่อวิเคราะห์สภาพผิวหน้า

5. Rekognition Model --ส่งไปยัง--> S3 bucket/results/
> * หลังวิเคราะห์จะเก็บผลลัพธ์ในรูปแบบ JSON ไว้ใน S3 ที่โฟลเดอร์ /results/

6. Product Catalog Mapping
> * จากนั้นจะมีการแนะนำสินค้า โดยจะเป็นส่วนของ Product Catalog Mapping ที่จะแนะนำสินค้าให้ตรงกับสภาพผิว

เหตุผลในการออกแบบเช่นนี้
> * มีการใช้ Presigned URL สำหรับการอัปโหลดไฟล์ ซึ่งควรช่วยลดภาระงานและค่าใช้จ่ายของ Lambda/API Gateway
> * สามารถทำงานที่ไม่ต้องรอคอยและแยกส่วนชัดเจน เช่น หาก analyze_skin.py หรือ Rekognition มีปัญหา ระบบอัปโหลดไฟล์ก็จะยังทำงานได้ปกติ
> * ผลลัพธ์ที่เป็น JSON ใน S3 เป็นผลลัพธ์ที่ services อื่น ๆ สามารถเข้ามาใช้ต่อยอดได้ง่าย เช่น การนำไปเทรนโมเดล หรือ การนำไปสร้าง reports ในอนาคต เป็นต้น

### รูปแบบที่ 3 : Product Catalog  
โครงสร้าง Workflow

1. Load Raw Dataset: 
> * ดาวน์โหลดไฟล์จาก S3 (product-csv) มายัง Google Colab หรือเครื่อง Local
ตรวจสอบโครงสร้างเบื้องต้น เช่น column, datatype, และจำนวน record
2. Data Cleaning (Google Colab)
> - ลบ **missing values**  
> - จัดการ **invalid records** (เช่น `brand = null`, `price < 0`)  
> - ลบ **duplicate records**  
> - เปลี่ยนข้อความทั้งหมดให้เป็น **lowercase** เพื่อความสม่ำเสมอ และลดการซ้ำจากการสะกดต่างกัน  
>   (เช่น “L’Oréal” กับ “l’oreal”)  
> - ใช้ **regex** ในการลบสัญลักษณ์ พื้นที่ว่าง (whitespace) หรือเครื่องหมายพิเศษที่ไม่จำเป็น  
>   เช่น ™, ®, !, @, # ออกจากข้อความในคอลัมน์ `brand`, `name`, และ `ingredients`  
> - จัดการข้อมูลในคอลัมน์ `ingredients`:  
>   - แยกข้อความส่วนผสมออกจากกันด้วย comma (`,`)  
>   - ลบคำที่ซ้ำในรายการเดียวกัน เช่น `"water, aqua, water"` → `"water, aqua"`  
>   - กำจัดข้อความที่ไม่ใช่ส่วนผสม เช่น ข้อความโฆษณา (“for glowing skin”, “clinically proven”)  
>   - ตรวจสอบและแก้ไขกรณีที่แถวเดียวมีข้อมูลของหลายผลิตภัณฑ์รวมกัน เพื่อให้แต่ละ record สอดคล้องกับสินค้าหนึ่งรายการเท่านั้น  
> - ตรวจสอบช่วงค่าของ `rank` ให้อยู่ในช่วง **0–5** และปรับค่าที่เกินขอบเขตให้ถูกต้อง  
> - จัดการค่าของ `skin_type` (Combination, Dry, Normal, Oily, Sensitive) หากแถวใดมีค่าเป็น `0` ทุกประเภท จะทำการ drop แถวนั้น
3. Data Normalization
> - แปลงหน่วยของราคาให้เป็นบาท (฿)
> - แปลงชื่อหมวดหมู่สินค้าให้สอดคล้องกัน เช่น Moisturizer, moisture, moisturizing → moisturizer
4. Export & Upload to S3
> - Output file: product_cleaned.csv
> - Destination: Amazon S3 (product-clean-csv)
5. เขียน lambda function สำหรับดึงข้อมูล product มาแสดงผล
> * ตามเงื่อนไขคือ ถ้าผลลัพธ์จาก rekognition ออกมาเป็นผิวมัน จะต้องแสดงผลลัพธ์ product สำหรับผิวมันออกมา
> * โดยเราจะยังไมได้เชื่อมกับผลลัพธ์ที่ได้จาก rekognition จริงๆ ตอนนี้จะเป็นเพียงจากจำลองข้อมูลในรูปแบบ json ซึ่งจะเป็นรูปแบบทีได้มาจากผลลัพธ์ของ rekognition

เหตุผลการออกแบบ
> * แยกการจัดเก็บข้อมูลเป็น Raw Zone และ Processed Zone เพื่อความปลอดภัยและตรวจสอบย้อนกลับได้
> * ใช้ Google Colab เพื่อทำ Data Cleaning & Normalization ได้อย่างยืดหยุ่นและประหยัดต้นทุน
> * ลบ missing, invalid, และ duplicate records เพื่อให้ข้อมูลสะอาดและเชื่อถือได้
> * แปลงข้อความเป็น lowercase เพื่อให้รูปแบบข้อมูลสม่ำเสมอ
> * ลบแถวที่ skin_type เป็นศูนย์ทุกประเภท เพื่อคงเฉพาะข้อมูลที่ใช้ได้จริง
> * ทำ Normalization เช่น แปลงหน่วยราคาเป็นบาท และปรับชื่อหมวดหมู่สินค้าให้เป็นมาตรฐาน
> * ส่งออกไฟล์ product_cleaned.csv กลับไปยัง S3 (Processed Zone) เพื่อให้ระบบอื่นใช้งานได้ทันที
> * เขียน Lambda Function สำหรับดึงข้อมูลสินค้าและจำลองผลลัพธ์การแนะนำจาก JSON ก่อนเชื่อมต่อกับ Rekognition จริง

***

## ผลการ validate ว่าการแปลงข้อมูลดำเนินการได้อย่างถูกต้อง

### 1. Offline Training Data
Lambda preprocess-images 
> * ทำงานสำเร็จ เห็นใน CloudWatch log ว่ามีการแปลงไฟล์กว่า 1,000 รูป และเขียนไปยัง preprocessed/images/ สำเร็จ
> * ภาพทั้งหมดถูก resize เป็น 640×640 แบบ letterbox โดยคงสัดส่วน

Lambda coco-to-rek-manifest 
> * สร้าง train.manifest และ val.manifest ได้ครบ พร้อม log สรุปคลาสทั้งหมด
> * รูปแบบ manifest ถูกต้องตามสเปก Rekognition
> * ไฟล์ที่อ้างถึงใน manifest มีอยู่จริงใน S3
> * แมตช์ชื่อไฟล์ได้ครบทุกภาพ (ไม่มี Missing)

Lambda validate-dataset
> * โหลด coco.json ได้ครบทั้ง images, annotations, categories
> * ไม่มี id หรือชื่อไฟล์ซ้ำ / ไม่มี path หาย / ไม่มี metadata ผิดสเปก
> * รายงานผลผ่าน CloudWatch: "images_raw": 1130, "images_processed": 1130, "annotations": 14439, "categories": 11, "ok": true


### 2. Online Ingestion Data
> * ในฝั่ง Frontend มีการตรวจสอบ MIME Type โดยอยู่ใน script.js ที่บรรทัด
> * ... if (file.type.startsWith('image/')) ...

> * ในฝั่ง Backend จะมีการตรวจสอบนามสกุลไฟล์ (File Extension) เทียบกับลิสต์ที่อนุญาตไว้ (ในโค้ด lambda_presigner.py)

> * ลิสต์นามสกุลไฟล์ที่อนุญาต
ALLOWED_EXT = {"jpg": "image/jpeg", "jpeg": "image/jpeg", "png": "image/png"}
> * โค้ดที่ใช้ตรวจสอบ
extension = file_name.rsplit('.', 1)[-1].lower()
if extension not in ALLOWED_EXTENSIONS:

### 3. Product Catalog
> * ได้ไฟล์ data format csv ที่พร้อมใช้งาน นำเข้า aws และใช้ในขั้นตอนต่อไป
> * การแมปข้อมูลผลิตภัณฑ์ (Product Mapping) กับผลลัพธ์ที่ได้มาจากการวิเคราะห์ผิวหน้าของ user เพื่อให้แน่ใจว่าใน catalog ของสินค้ามีการเชื่อมโยงที่ถูกต้องระหว่างข้อมูลที่เกี่ยวข้อง เช่น ชื่อสินค้า, หมวดหมู่, ราคา และรายละเอียดอื่น ๆ
> * ตรวจสอบให้แน่ใจว่า ข้อมูลสินค้า ถูกแปลงและอัปเดตให้ตรงกับระบบที่ใช้ (เช่น การเชื่อมโยงภาพ, รายละเอียดสินค้า)
> * การทำ Mapping ระหว่างไฟล์ผลิตภัณฑ์ (Product Files) และแสดงผลในรูปแบบที่ถูกต้อง
> * ตรวจสอบความถูกต้องของข้อมูลที่ได้จากแหล่งข้อมูล(.csv) หรือจากระบบภายใน (rekognition) เช่น การจับคู่ข้อมูลระหว่างฐานข้อมูลสินค้าในระบบกับฐานข้อมูลภายนอก


***

### Challenges & Solution: ปัญหาที่พบระหว่างดำเนินการและวิธีแก้ไขปัญหาที่ได้ดำเนินการไป หรือวางแผนว่าจะแก้ไขในรอบรายงานถัดไป

🔸 ปัญหา 1: ชื่อไฟล์ใน COCO ไม่ตรงกับไฟล์จริงใน S3
> * อาการ: Rekognition ขึ้น error missing image source
> * แนวทางแก้: เพิ่มการจับคู่ชื่อไฟล์ 3 ชั้น (hash → normalize → fuzzy) เพื่อให้ระบบแมตช์ได้แม่นยำแม้มีความคลาดเคลื่อน

🔸 ปัญหา 2: Manifest ใช้คีย์ metadata ผิดสเปก
> * อาการ: Rekognition error ERROR_INVALID_LABEL_ATTRIBUTE_METADATA_FORMAT
> * แนวทางแก้: เปลี่ยนชื่อคีย์เป็น "bounding-box" และ "bounding-box-metadata" ให้ตรงกับสเปก AWS และใส่ class-map พร้อม metadata ครบทุกช่อง

🔸 ปัญหา 3: Rekognition ไม่สามารถอ่านไฟล์จาก S3 ได้
> * อาการ: รูปขึ้น “กรอบสีแดง” ใน Console
> * แนวทางแก้: เปิดสิทธิ์ ACL (Access Control List) ให้ Rekognition สามารถอ่าน path /preprocessed/images/* และ /manifest/* ได้อย่างถูกต้อง

🔸 ปัญหา 4: Bounding box มากเกินไปในบางภาพ
> * อาการ: ERROR_TOO_MANY_BOUNDING_BOXES
> * แนวทางแก้: เพิ่มขั้นตอน filter ใน Lambda เพื่อจำกัดจำนวน bounding box ต่อภาพ (≤ 50 กล่อง) และตัดกล่องที่เล็กกว่าเกณฑ์ออก

🔸 ปัญหา 5: Class Imbalance (Match Incomplete)
> * อาการ: บางคลาสมีภาพน้อยมาก เช่น Whiteheads, Dry-Skin เนื่องจากตอนแรกได้เพียง 51 รูป เพราะ Lambda preprocess-images แมตช์ไฟล์ไม่ครบ (ชื่อไม่ตรง)
> * แนวทางแก้: ปรับโค้ดให้แมตช์ครบทุกภาพ เพิ่มความสมดุลของ dataset

🔸 ปัญหา 6: Preprocess partial (1000 cap)
> * อาการ: รูปบางส่วนไม่ถูกแปลง เพราะ Lambda preprocess-images มีลิมิตในการประมวลผลครั้งละ 1000 ภาพ
> * แนวทางแก้: ปรับโค้ด Lambda ให้รองรับการแบ่ง batch และเพิ่มลิมิตเป็น 2000 ภาพต่อรัน เพื่อให้ประมวลผลครบทุกไฟล์

🔸 ปัญหา 6: Training Cost เกินเครดิต AWS Lab
> * อาการ: ค่าใช้จ่าย Rekognition พุ่งจาก $0.8 → $110 ภายในไม่กี่ชั่วโมง เนื่องจากโมเดลอยู่ในสถานะ Running (Active) ตลอดคืน
> * สาเหตุเพิ่มเติม:* จำนวนภาพที่มากกว่า 1,000 ภาพไม่ได้ทำให้ระบบคิดเงินโดยตรง แต่ทำให้เวลาในการเทรนโมเดลนานขึ้น ซึ่งส่งผลต่อค่าใช้จ่ายโดยรวม และหากโมเดลยังอยู่ในสถานะ Running หลังเทรนเสร็จ ระบบจะคิดค่าบริการต่อเนื่องจนกว่าจะ stop โมเดล
> * แนวทางแก้: ปิดและลบโมเดลที่ไม่ได้ใช้งานทันทีหลังเทรน

***


### แผนดำเนินขั้นต่อไป ส่วนที่จะทำใน Analysis phase
หลังจากได้ baseline model แล้ว ทีมจะเข้าสู่ ขั้นตอนการวิเคราะห์ผลการเทรนและปรับปรุงข้อมูล เพื่อเพิ่มความแม่นยำของโมเดลในรอบถัดไป
อาจจะมีการลองเชื่อมหน้าเว็บจริงที่ออกแบบไว้ กับ model และ function อื่นๆ ในการทำงาน , มีการเชื่อม rekognition กับการ mapping ว่าได้ผลลัพธ์ที่ถูกต้องไหม

***

**Insight**

<img alt="image" src="https://github.com/user-attachments/assets/d4984acc-cfc8-4f9c-b23c-d9c7cd9c67c9" />

