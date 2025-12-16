# โปรเจกต์:Corporate Investment Management System

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Data Integrity](https://img.shields.io/badge/Data%20Integrity-High-blue)
![Tech Stack](https://img.shields.io/badge/Stack-PowerApps%20%7C%20SharePoint%20%7C%20Data%20Modeling-orange)

##  Executive Summary (สรุปภาพรวมในมุม Data)
 Application นี้ถูกออกแบบมาเพื่อ **แก้ปัญหาข้อมูลที่ไม่มีโครงสร้าง (Unstructured Data)** และลดความผิดพลาดของข้อมูล (Human Error) ตั้งแต่ต้นน้ำ
ในฐานะผู้พัฒนา ผมเน้นการสร้าง **Standardized Data Entry** เพื่อให้ข้อมูลที่ถูกจัดเก็บมีความถูกต้อง (Accuracy) และพร้อมสำหรับการนำไปทำ Data Analytics หรือ Business Intelligence ต่อไปได้ทันที

---

##  The Business Challenge & Data Gap
ก่อนที่จะมีระบบนี้ องค์กรประสบปัญหา:
* **Data Fragmentation:** ข้อมูลถูกเก็บกระจัดกระจายใน Excel  ทำให้ยากต่อการรวบรวม
* **Data Quality Issues:** ข้อมูลมีความซ้ำซ้อน (Redundancy) และรูปแบบไม่เป็นมาตรฐาน
* **Lack of Visibility:** ไม่สามารถติดตามสถานะ (Tracking) หรือดูภาพรวมแบบ Real-time ได้

---

##  Data Architecture & Modeling 
> *Note: เนื่องจากข้อมูลจริงเป็นความลับของบริษัท แผนภาพด้านล่างจึงเป็นการจำลองโครงสร้างข้อมูล (Schema Design) ที่ผมออกแบบเพื่อรองรับ Business Logic*

ระบบนี้ถูกออกแบบโดยใช้ Relational Concept เพื่อลดความซ้ำซ้อนของข้อมูล:

```mermaid
erDiagram
    USERS ||--o{ REQUESTS : creates
    DEPARTMENTS ||--|{ USERS : has
    REQUESTS ||--|{ APPROVAL_LOGS : generates
    ASSETS ||--o{ REQUESTS : includes

    USERS {
        string UserID PK
        string Role
        string DepartmentID FK
    }
    REQUESTS {
        string RequestID PK
        date RequestDate
        string Status
        string UrgencyLevel
    }
    %% อธิบายเพิ่มเติม: ตารางนี้ถูกออกแบบให้เก็บ Log ทุก transaction เพื่อนำไปวิเคราะห์ TAT (Turn Around Time)
