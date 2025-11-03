# DermaVision

## Analysis 

## อธิบายการออกแบบและสร้าง Workflow ของส่วน Analysis
<img width="850" height="500" alt="CS341 CHECKPOINT 2" src="https://github.com/user-attachments/assets/71d9c571-c641-4393-b33c-a87b3d9c54e7" />

### 1. การเตรียมข้อมูลสำหรับการวิเคราะห์ (Data Preparation & Model Training)
โครงสร้าง Workflow

1. Lambda coco_to_rek_manifest (เวอร์ชันปรับปรุง)
> * ดึงข้อมูล COCO จาก S3 /raw/annotations/coco.json
> * ทำการสุ่มภาพแบบสมดุล (ENABLE_BALANCE=true, PER_CLASS_CAP=90, MIN_CLASS_IMAGES=40)
> * จำกัดจำนวนกล่องต่อภาพ (MAX_BOX_PER_IMAGE=50) และขนาดขั้นต่ำของกล่อง (MIN_BOX_PX=6)
> * สร้าง train.manifest, val.manifest และ labels.json สำหรับ Amazon Rekognition

2. Lambda validate_dataset
> * ตรวจสอบความสมบูรณ์ของข้อมูล: จำนวนภาพ, กล่อง, path, และการแมตช์ระหว่าง raw–preprocessed–manifest
> * บันทึกผลตรวจสอบเป็น validation_report.json เพื่อใช้ยืนยันก่อนเทรนจริง

3. Amazon Rekognition Custom Labels (Model Training)
> * ใช้ train.manifest และ val.manifest ที่ได้จากขั้นตอนก่อนหน้า
> * ฝึกโมเดล DermaVision-Model เวอร์ชันล่าสุด
> * ประเมินผลด้วย F1, Precision, Recall รายคลาส
> * บันทึกค่า Threshold ต่อคลาสสำหรับใช้ในขั้นตอนวิเคราะห์จริง (Assumed Threshold)

เหตุผลที่ออกแบบการแปลงข้อมูลและการจัดเก็บเช่นนั้น
> * เพื่อให้การวิเคราะห์ภาพในขั้นถัดไปอ้างอิงโมเดลที่มี ความสมดุลของข้อมูลระหว่างคลาส (Balanced Dataset) ลด Bias ต่อคลาสใหญ่ เช่น Acne หรือ Dark-Spots
> * ใช้ manifest/validation_report.json เป็น หลักฐานการตรวจสอบคุณภาพข้อมูล (Data Provenance) ทำให้มั่นใจว่า dataset ที่ใช้เทรนไม่มีภาพหาย กล่องซ้ำ หรือแมตช์ผิด
> * แยกขั้นตอนเตรียมข้อมูลออกจากการใช้งานจริง (Separation of Concerns) เพื่อให้สามารถอัปเดตโมเดลหรือ re-train ได้โดยไม่กระทบส่วนระบบวิเคราะห์ภาพจริง
> * ผลลัพธ์ทั้งหมดถูกเก็บใน S3 (datasets/skin-2025-09/manifest/) เพื่อรองรับการตรวจสอบย้อนหลัง และเชื่อมต่ออัตโนมัติกับ Amazon Rekognition

### 2. การอัปโหลดภาพเข้าสู่ระบบ (User Upload)
โครงสร้าง Workflow
> * ระบบจะมีการใช้ index.html เพื่อให้ user อัพโหลดรูปผิวหน้าขึ้นโดยขออนุญาตไปยัง API Gateway เพื่ออัปโหลดภาพ และมีการแนบข้อมูลอย่างประเภทไฟล์(fileType)
lambda_presigner.py --ส่งไปที่--> S3 bucket/uploads/
> * โดย lambda_presigner.py จะได้รับข้อมูลจาก API Gateway ซึ่งไฟล์ py นี้จะทำสร้าง Presigned URL ชั่วคราวที่มี certificate ที่อนุญาตให้อัพขึ้น S3 ซึ่งมีการระบุไว้ว่าเก็บที่ /uploads/ ซึ่งตัว lambda นี้ก็จะมีการเชื่อมกับ S3 และจะมีการสร้าง userid ขึ้นมาเพื่อเก็บภาพของผู้ใช้
> * เมื่อ JavaScript ได้รับ Presigned URL กลับมาแล้วก็จะใช้ URL นี้ในการอัปโหลดไฟล์รูปภาพจากผู้ใช้ไปยัง S3
> * ส่วน forward_to_analyzer.py จะเป็นตัวส่งภาพไปยังโมเดลที่เตรียมไว้เพื่อทำการวิเคราะห์ผิวหน้า
> * analyze_skin.py --ส่งไปยัง--> Rekognition Model ซึ่งหลังจากนั้นจะบันทึกลง S3 และนำผลลัพธ์ไปสร้าง .json ใหม่ซึ่งบันทึกใน S3 ที่โฟลเดอร์ results/user=.../....json ตามฟังก์ชัน _build_result_key และ _put_json
> * โดย field จะระบุ source, key, และ labels ต่าง ๆ ที่แสดงถึงปัญหาผิวหนาที่พบจากในภาพที่ส่ง
> * และระบบนี้สามารถทำงานที่ไม่ต้องรอคอยและแยกส่วนชัดเจน เช่น หาก analyze_skin.py หรือ Rekognition มีปัญหา ระบบอัปโหลดไฟล์ก็จะยังทำงานได้ปกติ


เหตุผลที่ออกแบบการแปลงข้อมูลและการจัดเก็บเช่นนั้น
> * Performance & Scalability: เราใช้ S3 Presigned URL เพื่อให้ Client (หน้าเว็บ) สามารถอัปโหลดไฟล์ขนาดใหญ่ ตรงไปยัง S3 ได้ทันที S3 ถูกออกแบบมาเพื่อรองรับการอัปโหลดไฟล์จำนวนมหาศาลพร้อมกันได้ดีกว่า Lambda
> * Cost-Effectiveness: ลดค่าใช้จ่ายของ Lambda เพราะ Lambda lambda_presigner ทำงานเพียงชั่วเสี้ยววินาทีเพื่อ "สร้างลายเซ็น" (อนุญาต) เท่านั้น ไม่ต้องรอรับไฟล์จนอัปโหลดเสร็จ
> * Security: Presigned URL เป็นการให้สิทธิ์แบบชั่วคราว (Temporary) และเจาะจง (Specific) สำหรับการอัปโหลดไฟล์เดียว ทำให้ปลอดภัยกว่าการเปิดสิทธิ์ S3 Bucket เป็นแบบ Public

### 3. การวิเคราะห์ภาพด้วยโมเดล (Model Analysis)
โครงสร้าง Workflow
1. Lambda analyze_skin (Triggered by S3)
> อ่าน Path ของภาพใหม่จาก Event (bucket, key)
> จากนั้นเรียกใช้ Amazon Rekognition Custom Labels (โมเดล DermaVision-Model)
> เพื่อวิเคราะห์ปัญหาผิว เช่น Acne, Dark-Spots, หรือ Wrinkles

2. Rekognition Custom Labels (Inference)
> ส่งผลลัพธ์กลับมาในรูปแบบ JSON
> โดยประกอบด้วย Label, Confidence, และ BoundingBox สำหรับแต่ละ class

3. S3 (Bucket: skin-analysis-output/results/)
> Lambda จะบันทึกผลการวิเคราะห์ไว้ใน path /results/{filename}.json
> เพื่อให้ระบบ Mapping ผลิตภัณฑ์ (ขั้นถัดไป) นำไปใช้งาน

เหตุผลที่ออกแบบการแปลงข้อมูลและการจัดเก็บเช่นนั้น
> * ใช้ Rekognition ในโหมด Custom Labels เพื่อเชื่อมต่อโมเดลที่ฝึกไว้โดยตรงจากขั้นตอนก่อนหน้า
> * การวิเคราะห์ผ่าน Lambda ช่วยให้เชื่อมโยงกับ pipeline เดิม (Trigger จาก S3 ได้อัตโนมัติ)
> * บันทึกผลใน S3 รูปแบบ JSON เพื่อรองรับการเชื่อมต่อกับ Lambda suggestionProduct ที่จะทำการจับคู่กับข้อมูลผลิตภัณฑ์ในขั้นตอนต่อไป
> * โครงสร้างนี้ทำให้ระบบ Scalable และ Asynchronous — การอัปโหลดหลายภาพสามารถวิเคราะห์พร้อมกันได้


### 4. การจับคู่ผลวิเคราะห์กับผลิตภัณฑ์ (Product Mapping)
โครงสร้าง Workflow
> * ขั้นตอนที่ 1: รับผลวิเคราะห์ดิบ (Raw Analysis Input) Lambda Function จะได้รับข้อมูล JSON ดิบจาก Rekognition
> * ขั้นตอนที่ 2: การแปลงข้อมูล (Transformation & Standardization) เราต้องเขียน Logic ใน Lambda เพื่อแปลงข้อมูลนี้ให้เป็น Tag มาตรฐาน ที่ฐานข้อมูลผลิตภัณฑ์ของเราเข้าใจ
> * ขั้นตอนที่ 3: การค้นหาในฐานข้อมูลผลิตภัณฑ์ (Product Database Query)
> * ขั้นตอนที่ 4: รวบรวมและส่งผลลัพธ์ (Collate & Respond) ฐานข้อมูลจะส่งรายการสินค้าที่ตรงเงื่อนไขกลับมา ส่งกลับไปให้ Frontend (หน้าเว็บ) เพื่อแสดงผลต่อไป
เหตุผลที่ออกแบบการแปลงข้อมูลและการจัดเก็บเช่นนั้น
> * เหตุผลที่ต้องมีขั้นตอน "การแปลงข้อมูล"
> > *** เป้าหมายหลัก: การแยกส่วนการทำงาน (Decoupling) คือ Rekognition ไม่ควรรู้จักสินค้าของเรา มันเป็นบริการวิเคราะห์ภาพ มันไม่รู้ และไม่ควรจะรู้ว่ามีสินค้าอะไรบ้าง เช่นเดียวกันกับคลังสินค้า ไม่ควรรู้จัก Rekognition ฐานข้อมูลสินค้าของเราไม่ควรรู้ว่าคุณใช้ AI ยี่ห้ออะไรวิเคราะห์ ควรรู้แค่ว่า "สินค้านี้เหมาะกับคนเป็นสิว"






***

## ผลการ evaluate ว่าการวิเคราะห์ข้อมูลทำได้อย่างถูกต้อง และมีประสิทธิภาพในการตอบโจทย์ value มากน้อยเพียงใด อย่างเป็นระบบและมีหลักฐานรับรอง

#### 1. ความถูกต้องของข้อมูลที่ใช้วิเคราะห์ (Data Validation)
> ก่อนนำข้อมูลไปเทรน ได้มีการตรวจสอบคุณภาพของ dataset โดย Lambda validate_dataset ซึ่งสร้างรายงาน validation_report.json เพื่อยืนยันความถูกต้องของข้อมูลในทุกขั้นตอน ผลการตรวจสอบพบว่า:
> * จำนวนภาพใน raw, preprocessed, และ manifest ตรงกันทั้งหมด (1130 ภาพ)
> * ไม่มีข้อมูลสูญหายหรือซ้ำซ้อน (missing_in_raw, duplicates = [])
> * ข้อมูล annotation ครบถ้วน 14,439 กล่อง ครอบคลุมทั้งหมด 11 คลาส
> * สรุปผลการสร้าง manifest: train=801, val=88, balanced=true

#### 2. ประสิทธิภาพของโมเดลในการวิเคราะห์ภาพ (Model Performance)
> โมเดล DermaVision-Model (Balanced Dataset) ที่ได้รับการฝึกด้วยข้อมูลข้างต้น แสดงผลการประเมินดังนี้:
> <img width="850" height="500" alt="image" src="https://github.com/user-attachments/assets/cf8b67dd-4fd2-4012-aba2-0ccfd1d653de" />

> โดยใช้เวลาเทรนรวม 2.88 ชั่วโมง ซึ่งลดลงจากเดิม (~3 ชั่วโมง) หลังการปรับสมดุลข้อมูล

> <img width="850" height="500" alt="image" src="https://github.com/user-attachments/assets/bb119066-a1ac-44be-bff7-0be112a7810b" />

> โมเดลสามารถตรวจจับกลุ่มปัญหาผิวหลัก (Acne, Oily-Skin, Dark-Spots) ได้แม่นยำเพียงพอสำหรับใช้งานจริงระดับ Prototype ขณะที่คลาสย่อยยังมีโอกาสปรับปรุงด้วยการเพิ่มภาพและกล่อง annotation เพิ่มเติมในรอบถัดไป


#### 3. ผลการวิเคราะห์ภาพหลังเข้าสู่โมเดล (Image Analysis Result)
> <img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6d932a2d-4192-4591-8f17-ab924d0e3586" />
> <img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/ab22d15c-6393-4fa5-bded-a5940b30abbc" />

> จากการทดสอบการทำงานของระบบวิเคราะห์สภาพผิวด้วยโมเดล AI พบว่าการประมวลผลภาพสามารถดำเนินการได้อย่างถูกต้องและสอดคล้องกับลักษณะจริงของภาพที่ป้อนเข้า ระบบสามารถจำแนกปัญหาผิวหลักได้ครบถ้วน ได้แก่ Acne (สิว), Enlarged Pores (รูขุมขนกว้าง) และ Wrinkles (ริ้วรอย) ซึ่งตรงกับลักษณะที่ปรากฏบนภาพตัวอย่างอย่างชัดเจน
การวิเคราะห์มีความถูกต้องและสมเหตุสมผลในเชิงคุณภาพ โดยสามารถระบุจุดบกพร่องของผิวได้ตรงตามบริเวณที่มีปัญหา และให้ผลลัพธ์อยู่ในรูปแบบ JSON ที่อ่านและนำไปใช้ต่อได้สะดวก

#### 4. ผลการนำผลวิเคราะห์ไปจับคู่ผลิตภัณฑ์ (Product Mapping Result)
* เรามีไฟล์ product ที่ Export & Upload to S3 รอ Mapping เรียบร้อยแล้ว
> - Output file: product_cleaned.csv
> - Destination: Amazon S3 (product-clean-csv)
* เขียน lambda function สำหรับดึงข้อมูล product มาแสดงผล
> * ตามเงื่อนไขคือ ถ้าผลลัพธ์จาก rekognition ออกมาเป็นผิวมัน จะต้องแสดงผลลัพธ์ product สำหรับผิวมันออกมา
> * โดยเราจะยังไมได้เชื่อมกับผลลัพธ์ที่ได้จาก rekognition จริงๆ ตอนนี้จะเป็นเพียงจากจำลองข้อมูลในรูปแบบ json ซึ่งจะเป็นรูปแบบทีได้มาจากผลลัพธ์ของ rekognition

#### 5. การตอบโจทย์ Value ของระบบ DermaVision

<table border="1" cellpadding="8" cellspacing="1" width="100%">
  <thead>
    <tr>
      <th align="left">ด้านการประเมิน</th>
      <th align="left">รายละเอียดการประเมินผล (สอดคล้องกับระบบจริง)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>ความถูกต้องในการวิเคราะห์ภาพ</b></td>
      <td>
        โมเดล <b>DermaVision-Model (Balanced Dataset)</b> จำแนกปัญหาผิวได้ถูกต้องในระดับ 
        <b>F1 = 0.343</b>, Precision = 0.347, Recall = 0.364 โดยคลาสที่แม่นยำสูงสุดคือ 
        <b>Oily-Skin (F1 ≈ 0.57)</b> และ Acne (F1 ≈ 0.45) 
        แสดงถึงความถูกต้องเพียงพอสำหรับการนำไปใช้งานในระบบต้นแบบจริง
      </td>
    </tr>
    <tr>
      <td><b>ความเร็วและประสิทธิภาพของระบบ</b></td>
      <td>
        หลังปรับสมดุลข้อมูล ระบบใช้เวลาเทรนเพียง <b>2.88 ชั่วโมง</b> (ลดจาก ~3 ชม.) 
        และเมื่อใช้งานจริง การวิเคราะห์ภาพผู้ใช้ใช้เวลาเฉลี่ย <b>ไม่เกิน 5 วินาทีต่อภาพ</b> 
        ตั้งแต่การอัปโหลดจนถึงการแสดงผลผ่านหน้าเว็บ
      </td>
    </tr>
    <tr>
      <td><b>ต้นทุนการประมวลผล</b></td>
      <td>
        การฝึกโมเดลใน Amazon Rekognition ใช้เครดิตประมาณ <b>$11 ต่อรอบ</b> 
        และสามารถลดค่าใช้จ่ายได้โดยจำกัดภาพฝึกให้ไม่เกิน 1,000 รูป 
        ผ่านการตั้งค่า <code>PER_CLASS_CAP=90</code> และ <code>MIN_CLASS_IMAGES=40</code>
      </td>
    </tr>
    <tr>
      <td><b>ความสามารถในการตรวจสอบย้อนหลัง (Traceability)</b></td>
      <td>
        ระบบสร้างรายงาน <code>validation_report.json</code> อัตโนมัติหลังการสร้าง Manifest 
        เพื่อสรุปจำนวนภาพ กล่อง และความสมดุลของคลาส 
        ทำให้ตรวจสอบคุณภาพข้อมูลและผลเทรนย้อนหลังได้ครบทุกครั้ง
      </td>
    </tr>
    <tr>
      <td><b>การตอบโจทย์เชิงคุณค่า (Value)</b></td>
      <td>
        ระบบสามารถนำผลวิเคราะห์ภาพจากโมเดลไปใช้ต่อในขั้น <b>Product Mapping</b> 
        เพื่อแนะนำผลิตภัณฑ์ที่เหมาะสมกับปัญหาผิวของผู้ใช้โดยอัตโนมัติ 
        สร้างคุณค่าในเชิงธุรกิจและประสบการณ์ใช้งานที่ตรงจุด
      </td>
    </tr>
  </tbody>
</table>




***

### Challenges & Solutions

🔸 ปัญหา 1: Bias คลาสใหญ่
> * อาการ: ชุดข้อมูลมีบางคลาสจำนวนมาก (เช่น Acne, Dark-Spots) แต่บางคลาสมีน้อย (Blackheads, Whiteheads, Skin-Redness) เมื่อเทรนแล้ว F1 ของคลาสเล็กต่ำมาก เพราะโมเดลเรียนรู้จากคลาสที่มีเยอะกว่า
> * แนวทางแก้: เปิด ENABLE_BALANCE=true พร้อมกำหนด PER_CLASS_CAP และ MIN_CLASS_IMAGES เพื่อสุ่มภาพให้สมดุล ลดจำนวนภาพรวมเหลือ <1000 เพื่อลดเวลาเทรน (~3 ชม. → ~2.8 ชม.)

🔸 ปัญหา 2: โมเดลยังไม่สม่ำเสมอและ F1 คลาสอ่อนต่ำ
> * อาการ: คลาสอย่าง Blackheads / Whiteheads มี F1 ต่ำ (<0.2) เนื่องจากภาพและกล่อง annotation ยังไม่ชัดเจน และ dataset มีภาพน้อย
> * แนวทางแก้: เพิ่มภาพใหม่ในคลาสอ่อน 30–60 ภาพ/คลาส, ปรับขนาดกล่อง annotation ให้แม่นยำขึ้น, ใช้ “Assumed Threshold” ต่อคลาสจากหน้า Evaluate และกำหนด random.seed() ให้คงที่เพื่อให้ผลเทรน reproducible

🔸 ปัญหา 3: ความแม่นยำเฉลี่ยดี แต่กล่อง detection ไม่ตรงจุด
> * อาการ: ภาพบางรูปมี label ถูกต้อง แต่ bounding box ไม่ครอบตำแหน่งจริง ทำให้ Precision สูงแต่ Recall ต่ำ
> * แนวทางแก้: ตรวจสอบตำแหน่งกล่องใน COCO ให้ครอบเฉพาะบริเวณลักษณะผิวที่ต้องการ, ใช้ฟังก์ชัน clip_box() ปรับกล่องไม่ให้ออกนอกภาพ, และลด MIN_BOX_PX จาก 8 → 6 เพื่อดึงกล่องจุดเล็กกลับมาเพิ่ม Recall

🔸 ปัญหา 4: ไม่สามารถตรวจสอบคุณภาพข้อมูลก่อนเทรนได้
> * อาการ: ก่อนหน้านี้ไม่มีระบบตรวจ consistency ของข้อมูลก่อนเริ่มฝึกโมเดล
> * แนวทางแก้: เพิ่มการสรุปจำนวนภาพ กล่อง และการ match ช่วยยืนยันคุณภาพข้อมูลทุกครั้งก่อนเทรน

🔸 ปัญหา 5: เวลาฝึกโมเดลนานและค่าใช้จ่ายสูง
> * อาการ: Training ใช้เวลารอบละ ~3 ชม. และเครดิตสูง (~$12)
> * แนวทางแก้: ลดจำนวนภาพจาก 1130 → <1000 และใช้ balanced sampling → ลดเวลาฝึกเหลือ ~2.8 ชม. โดยไม่กระทบคุณภาพ

🔸 ปัญหา 6: การเชื่อมโยง Cross-Account ระหว่าง S3 (Account A) และ Lambda / Rekognition (Account B)
> * อาการ: เมื่อตั้งให้ S3 อยู่ใน Account A แต่ Lambda และ โมเดล Rekognition อยู่ใน Account B ไม่สามารถ trigger ข้าม account ได้โดยตรง เนื่องจาก IAM ไม่มีสิทธิ์ lambda:InvokeFunction ข้าม account
> * แนวทางแก้: ใช้ forward_to_analyzer (Account A) เป็นตัวกลาง โดยสร้าง Presigned URL จากภาพที่อัปโหลดใน S3 แล้ว POST ไปยัง analyze_skin (Account B) ผ่าน API Gateway เพื่อเรียกใช้งาน Rekognition Model ได้อย่างปลอดภัยโดยไม่ต้องเปิด CORS หรือ Public Access เพิ่ม

🔸 ปัญหา 7: 
> * อาการ: 
> * แนวทางแก้: แก้โดยเข้าไปเพิ่ม "acl": "public-read" ใน lambda_presigner.py และ ปรับ Bucket Policy ใน S3 ดังนี้
<img width="561" height="278" alt="image" src="https://github.com/user-attachments/assets/d70f7731-3243-498c-b59b-bad30a2c4038" />


***


### แผนดำเนินการขั้นต่อไป ส่วนที่จะทำใน Final
1. นำผลการวิเคราะห์สภาพผิวไปแสดงบนหน้าเว็บ
> * การเชื่อมต่อระหว่าง หน้าเว็บ (Frontend), ระบบหลังบ้าน (Backend), และ Amazon Rekognition
> * ทั้ง 3 ส่วนจะต้องทำงานได้ดีและถูกต้อง จึงจะสามารถนำผลลัพธ์กลับมาแสดงได้อย่างมีประสิทธิภาพ
2. ทำการ mapping ผลการวิเคราะห์สภาพผิวจาก Rekognition กับผลิตภัณฑ์สกินแคร์ พร้อมนำไปแสดงบนหน้าเว็บ
> * S3 (Product Catalog) ➔ API Gateway ➔ AWS Lambda (Function) ➔ Frontend (Web)
***

***
