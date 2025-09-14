- อธิบายออกแบบ + สร้าง flow ของ ingestion -> storage พร้อมเหตุผลทำไม
- ผลการศึกษาสำรวจข้อมูลที่จัดเก็บ EDA
- Challenges & Solution ปัญหาที่พบระหว่างทำ พร้อมวิธีแก้ไข
- แผนดำเนินขั้นต่อไป ในส่วน transformation phase

### Checkpoint 1

1. อธิบายออกแบบ + สร้าง flow ของ ingestion -> storage พร้อมเหตุผลทำไม

**User Upload:** 
> * ผู้ใช้ถ่ายภาพ → อัปโหลดผ่าน Frontend (Web/Mobile App)

**API Gateway + Lambda:** 
> * รับ request, ตรวจสอบสิทธิ์, validate ไฟล์ และ metadata

**Storage Layer:**
> * Amazon S3 → เก็บไฟล์ภาพต้นฉบับ
> * Amazon DynamoDB / RDS → เก็บ metadata เช่น ชื่อไฟล์, ขนาด, เวลาอัปโหลด, user_id ฯลฯ

**Notification & Monitoring:**
> * Amazon SNS → Trigger event ไปยัง Lambda (เช่น สำหรับ preprocessing)
> * CloudWatch Logs/Metrics → ตรวจสอบความสำเร็จ/ความผิดพลาดในการ ingestion

**คำอธิบายเพิ่มเติม:**
> * Scalability: S3 รองรับไฟล์จำนวนมากและหลากหลายขนาด
> * Separation of Concerns: แยกไฟล์ (S3) ออกจาก metadata (DynamoDB/RDS) → query ง่ายขึ้น
> * Automation: ใช้ SNS + Lambda ทำงานอัตโนมัติ
> * Security: API Gateway + IAM roles จำกัดสิทธิ์การเข้าถึง