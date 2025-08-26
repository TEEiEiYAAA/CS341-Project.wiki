## DermaVision

### รายชื่อสมาชิก
<table border="1" cellpadding="8" cellspacing="1" width="100%">
  <thead>
    <tr>
      <th align="left">ชื่อ-นามสกุล</th>
      <th align="right">รหัสนักศึกษา</th>
      <th align="left">ชื่อ Account GitHub</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>นางสาวธวัลหทัย เทียมทอง</td>
      <td align="right">6609650111</td>
      <td><a href="https://github.com/tha15thai">tha15thai</a></td>
    </tr>
    <tr>
      <td>นางสาวกนกพร พรรณปัญญา</td>
      <td align="right">6609650152</td>
      <td><a href="https://github.com/Kanokporn-6609650152">NgerNgaEiiei</a></td>
    </tr>
    <tr>
      <td>นางสาวชลธาร ศิลปาจารย์</td>
      <td align="right">6609650269</td>
      <td><a href="https://github.com/Chonr">Chonr</a></td>
    </tr>
    <tr>
      <td>นายธีรัตม์ ศรีสุโข</td>
      <td align="right">6609650442</td>
      <td><a href="https://github.com/TEEiEiYAAA">TEEiEiYAAA</a></td>
    </tr>
    <tr>
      <td>นายปริญ จิระมหาโภคี</td>
      <td align="right">6609650475</td>
      <td><a href="https://github.com/FujiDesu">FujiDesu</a></td>
    </tr>
  </tbody>
</table>


***

### Problem Statement:

อธิบายปัญหาหรือความต้องการ (จากธุรกิจ / ชุมชน / องค์กร / โครงการ)
> ปัจจุบันผู้บริโภคให้ความสำคัญกับการดูแลสุขภาพและความงามมากขึ้น โดยเฉพาะการเลือกใช้ผลิตภัณฑ์ที่เหมาะสมกับสภาพผิวและปัญหาส่วนบุคคล การวิเคราะห์ผิวหน้าและผิวกายมักต้องอาศัยผู้เชี่ยวชาญหรือเครื่องมือที่มีราคาแพง ทำให้การเข้าถึงยาก โครงการนี้จึงมุ่งเน้นพัฒนาโมเดล AI เพื่อช่วยวิเคราะห์สภาพผิวหน้าและผิวกายผ่านภาพถ่ายของผู้ใช้ และให้คำแนะนำผลิตภัณฑ์ด้าน Health, Beauty & Wellness อย่างเหมาะสม เช่น ครีมบำรุง กันแดด วิตามิน หรืออาหารเสริม ปัญหาความสะดวกในการเดินทางไปพบแพทย์หรืองบประมาณที่อาจมีไม่พอสำหรับบางคนอาจถูกแก้ไขโดยนำ AI เข้ามาช่วยเหลือและทำให้สามารถเข้าถึงง่ายมากขึ้นและราคาที่สมเหตุสมผล

ผู้มีส่วนเกี่ยวข้อง (Stakeholders)
> * ผู้ใช้งานทั่วไป
> * พนักงาน IT ผู้ที่ต้องดูแลระบบต่อ
> * หัวหน้าโครงการ หรือผู้บริหาร บริษัทgosoft
> * ทีมนักวิจัย/แพทย์
> * business partner (บริษัทผลิตภัณฑ์ด้านความงามหรือสุขภาพ)
> * ทีมพัฒนาระบบ

***

### Objectives: ผลลัพธ์เชิงคุณค่าหรือผลกระทบ (Impact & Value)
> * ทำให้มี AI ที่สามารถช่วยวิเคราะห์และให้คำแนะนำเกี่ยวกับผิวหน้าและผิวกายจากภาพถ่ายของผู้ใช้ได้ 
> * ทำให้การปรึกษาความงามของผิวหน้าและผิวกายมีความสะดวกมากยิ่งขึ้น
> * เพิ่มโอกาสการเข้าถึงการดูแลสุขภาพและความงาม
> * ผู้ใช้งานทั่วไปสามารถวิเคราะห์สภาพผิวและรับคำแนะนำผลิตภัณฑ์ได้โดยไม่ต้องพึ่งผู้เชี่ยวชาญหรือเครื่องมือราคาแพง
> * สนับสนุนการเลือกผลิตภัณฑ์ได้อย่างเหมาะสมและตรงจุด
> * ระบบสามารถช่วยให้ผู้ใช้เลือกผลิตภัณฑ์ที่เหมาะสมกับสภาพผิว
> * สร้างมูลค่าเพิ่มทางธุรกิจ จากการให้คำแนะนำผลิตภัณฑ์
> * มีคุณค่าทางวิชาการและการเรียนรู้
> * ช่วยให้คนทั่วไปตระหนักถึงความสำคัญของการดูแลผิวและสุขภาพแบบเฉพาะบุคคล (Personalized Health & Beauty) ทำให้มีคุณภาพชีวิตที่ดีขึ้น

***

### Data Sources: อธิบายแหล่งข้อมูลที่จะใช้ (ประเภท ขนาด รูปแบบ วิธีเข้าถึงหรือให้ได้มาซึ่งข้อมูลนั้น)
> ข้อมูลหลักที่ใช้ในโครงการประกอบด้วย:
> * ภาพถ่ายใบหน้า (Image Dataset): ข้อมูลภาพที่ได้จากการเก็บรวบรวมโดยตรงจากผู้ใช้ทดลอง และจากแหล่งข้อมูลสาธารณะ โดยจัดเก็บในรูปแบบ JPG/PNG เพื่อใช้ในการวิเคราะห์สภาพผิว
> * ข้อมูลผลิตภัณฑ์ด้านสุขภาพและความงาม (Health & Beauty Product Data): ได้มาจาก Public Dataset เช่น Kaggle และ DermNet รวมถึงการรวบรวมเพิ่มเติม เพื่อเชื่อมโยงปัญหาผิวกับกลุ่มผลิตภัณฑ์ที่เหมาะสม จัดเก็บในรูปแบบ CSV/JSON
> * เอกสารทางการแพทย์ที่เกี่ยวข้องกับสภาพผิว (Medical Documents): เช่น งานวิจัยและบทความทางการแพทย์ ซึ่งจัดเก็บในรูปแบบ PDF เพื่อนำมาอ้างอิงและใช้เป็นองค์ความรู้ในการปรับปรุงโมเดล

***

### 5Vs Snapshot Analysis
Volume: 
> * มีการเก็บข้อมูลผิวหน้า รวมถึงภาพพร้อมกับ metadata ของไฟล์

Velocity: 
> * ผลการวิเคราะห์สภาพผิวใบหน้าควรคืนค่าผลลัพธ์/คำแนะนำ หลังทำการตรวจจับสภาพผิวบนใบหน้าแบบผลทันที

Variety: 
> * รูปสภาพผิวหน้า, ข้อมูลลักษณะของผิวในรูปแบบ text

Veracity: 
> * การตรวจจับสภาพผิวบนใบหน้าไม่สามารถวิเคราะห์ได้อย่างแม่นยำเทียบเท่าหมอ ขึ้นอยู่กับแต่ละบุคคล

Value: 
> * มีการให้ข้อมูลสภาพผิวและผลิตภัณฑ์แนะนำแก่ผู้ใช้บริการ เพื่อช่วยเพิ่มโอกาสในการเลือกผลิตภัณฑ์ที่ตรงกับความต้องการจริงของผู้ใช้ ซึ่งเป็นข้อมูลที่วิเคราะห์และถูกดึงมาจาก data ที่เก็บเอาไว้

***

### Initial Planning: แผนเบื้องต้นตาม Data Engineering Lifecycle
Checkpoint #1
> * Ingestion : นำข้อมูลเข้าจาก dataset และทำ mock database เบื้องต้น (ปัญหาผิวหน้า, คำแนะนำสินค้ากลุ่ม Health, Beauty & Wellness ที่เหมาะสม)
> * Storage : เก็บไฟล์ภาพใน local storage / mock DB
> * Transformation : ทำ preprocessing ภาพ (resize, normalize, augmentation) และเตรียม label dataset (เช่น oily, dry, wrinkle, dark spots, large pores)
> * Serving : Web UI เบื้องต้น และ Prototype
> * Governance : ใช้เฉพาะ open dataset/mock data ไม่มีข้อมูลส่วนบุคคลของผู้ใช้จริง

Checkpoint #2
> * Ingestion : เพิ่ม mock dataset ให้ครอบคลุมปัญหาผิว + ข้อมูลสินค้าเพิ่มเติม
> * Storage : สร้าง DB schema สำหรับเก็บปัญหาผิวและสินค้าที่เชื่อมโยง
> * Transformation : เทรน AI Model รุ่นแรก → จำแนกปัญหาผิว และสร้าง rule-based mapping ปัญหาผิว → กลุ่มสินค้าที่เหมาะ
> * Serving : Prototype pipeline: Image → Skin Problem → Recommended Product
> * Governance : ตรวจสอบความถูกต้องของ dataset และคุณภาพ labels

Checkpoint #3
> * Ingestion : รองรับการ อัปโหลดภาพจากผู้ใช้จริงผ่าน Web UI
> * Storage : จัดเก็บ user-uploaded images + ผลการวิเคราะห์ + product recommendation
> * Transformation : ปรับปรุง AI model → near real-time skin analysis และmapping ปัญหาผิวกับสินค้าแบบอัตโนมัติ
> * Serving : Web App prototype → ผู้ใช้อัปโหลด → โมเดลวิเคราะห์ → แสดงผลลัพธ์ + แนะนำสินค้า
> * Governance : ทำ anonymization (crop/blur) และpolicy สำหรับ consent และ data privacy

Final
> * Ingestion รองรับทั้ง dataset (training) และ user-uploaded images (real-time)
> * Storage : Unified storage (images + product DB + user feedback)
> * Transformation : Fine-tuned AI model วิเคราะห์ปัญหาผิว และ Recommendation Engine (rule-based → ML content/collaborative filtering)
> * Serving : Dashboard + Prototype Mobile/Web App และแสดงผล Skin Analysis + Recommended Products + User Feedback
> * Governance : จัดทำ privacy policy & access control และมี data governance framework (dataset origin, versioning, anonymization)


***


### Success Criteria: วัดได้อย่างไรว่าโปรเจ็คสำเร็จ บรรลุตามเป้าหมายที่วางไว้
> * โมเดล AI สามารถวิเคราะห์สภาพผิวหน้า, ผิวกายและปัญหาผิวจากภาพถ่ายของผู้ใช้ได้อย่างแม่นยำ รวมถึง ให้คำแนะนำสินค้าประเภท Health, Beauty & Wellness ได้อย่างเหมาะสม
> * ถ้าโมเดลมีความแม่นยำตามเกณฑ์, Recommendation ใช้งานได้จริงและตรงความต้องการผู้ใช้, Prototype ทำงานครบวงจร และผู้ใช้พึงพอใจ ≥ 80% → ถือว่าโครงการนี้ สำเร็จตามเป้าหมาย