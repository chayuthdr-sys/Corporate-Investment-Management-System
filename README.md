# โปรเจกต์:Corporate Investment Management System

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Data Integrity](https://img.shields.io/badge/Data%20Integrity-High-blue)
![Tech Stack](https://img.shields.io/badge/Stack-PowerApps%20%7C%20SharePoint%20%7C%20Data%20Modeling-orange)

##  Executive Summary (สรุปภาพรวมในมุม Data)
 Application นี้ถูกออกแบบมาเพื่อ **แก้ปัญหาข้อมูลที่ไม่มีโครงสร้าง (Unstructured Data)** ผู้ใช้งานต่างคนต่างทำข้อมูลแยกกัน และลดความผิดพลาดของข้อมูล ตั้งแต่ต้นน้ำ
ในฐานะผู้พัฒนา ผมเน้นการสร้างข้อมูลที่ถูกจัดเก็บมีความถูกต้อง (Accuracy) และพร้อมสำหรับการนำไปทำ Data Analytics หรือ Business Intelligence ต่อไปได้ทันที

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
    %% ==========================================================
    %% 1. ตารางหลัก (Fact Table) - INVESTMENT
    %% ==========================================================
    INVESTMENT {
        string Investment_ID PK "รหัสโครงการลงทุนหลัก"
        string Fiscal_Year "ปีงบประมาณ"
        string Plant FK "สถานที่/โรงงาน"
        string Investment_Objective "วัตถุประสงค์"
        string Purpose "รายละเอียดวัตถุประสงค์"
        string Master_Investment_Items "หมวดหมู่หลัก"
        string Proposal_Investment_Item "รายการย่อยที่เสนอ"
        string Investment_Type "ประเภทการลงทุน"
        string Status_Investment "สถานะปัจจุบัน"
        string Proposal_Number "เลขที่เสนอขอ"
        decimal ROI_Year "ROI (Year)"
        decimal IRR_Percent "%IRR"
        date PO_Issue_Plan "แผนวันที่ออก PO"
        string PO_Number FK "เลขที่ PO ที่เกี่ยวข้อง"
        date Start_Operations_Plan "แผนวันที่เริ่มใช้งาน"
        currency Master_Investment_Cost_THB "ต้นทุนรวมที่อนุมัติ"
        currency Investment_Budget_THB "งบประมาณที่จัดสรร"
        currency Proposal_Amount_THB "ยอดเงินที่เสนอขอ"
        currency PO_Issue_Amount_THB FK "ยอด PO ที่ออกจริง"
        currency Remaining_Budget "งบประมาณคงเหลือ"
        string Notes "หมายเหตุทั่วไป"
        string PO_Type FK "ประเภท PO"
        string Group FK "กลุ่ม"
        string Payment_Status "สถานะการชำระเงิน"
        string Account_Notes "หมายเหตุบัญชี"
    }

    %% ==========================================================
    %% 2. ตาราง Log/Transaction
    %% ==========================================================
    PO_LIST {
        string PO_Number PK "หมายเลข PO"
        string Investment_ID FK "เชื่อมกับโครงการลงทุน"
        decimal PO_Issue_Amount_THB "ยอดเงิน PO"
        date PO_Issue_Date "วันที่ออก PO"
        string Vendor_Name
    }

    BUDGET_TRANSFER {
        string Transfer_ID PK "รหัส Transaction การโอนงบ"
        date Transfer_Date "วันที่ทำรายการ"
        string From_Investment_ID FK "โครงการต้นทาง"
        string To_Investment_ID FK "โครงการปลายทาง"
        decimal Transfer_Amount "ยอดเงินที่โอน"
        string User_ID FK "ผู้ทำรายการ"
    }

    %% ==========================================================
    %% 3. ตาราง Master Data / Security
    %% ==========================================================
    INVESTMENT_USER {
        string User_ID PK "รหัสผู้ใช้งาน"
        string Full_Name "ชื่อ-นามสกุล"
        string Email
        string Department
    }

    PERMISSION_GROUP {
        string Group_ID PK "รหัสกลุ่มสิทธิ์"
        string Group_Name "ชื่อกลุ่ม"
    }

    %% ==========================================================
    %% 4. ตารางเชื่อมความสัมพันธ์ Many-to-Many
    %% ==========================================================
    USER_GROUP_MAP {
        string User_ID FK
        string Group_ID FK
    }

    GROUP_INVESTMENT_MAP {
        string Group_ID FK
        string Investment_ID FK
        string Permission_Level "ระดับสิทธิ์"
    }


    %% ==========================================================
    %% 5. ความสัมพันธ์ (Relationships)
    %% ==========================================================
    INVESTMENT ||--o{ PO_LIST : has
    INVESTMENT ||--o{ BUDGET_TRANSFER : is_involved_in
    INVESTMENT_USER ||--o{ BUDGET_TRANSFER : performs_transfer
    INVESTMENT_USER ||--o{ USER_GROUP_MAP : belongs_to
    PERMISSION_GROUP ||--o{ USER_GROUP_MAP : groups_user
    PERMISSION_GROUP ||--o{ GROUP_INVESTMENT_MAP : controls_access
    INVESTMENT ||--o{ GROUP_INVESTMENT_MAP : is_controlled_by
    %% กลุ่มสิทธิ์ถูกใช้ควบคุมการเข้าถึงโครงการ (Many-to-Many)
    PERMISSION_GROUP ||--o{ GROUP_INVESTMENT_MAP : controls_access
    INVESTMENT ||--o{ GROUP_INVESTMENT_MAP : is_controlled_by
```
# Example UI
<img width="792" height="443" alt="image" src="https://github.com/user-attachments/assets/ca5063a4-7f1a-4dec-83cf-fc6fc3a01507" />




##  Investment mockup dashboard 

```mermaid
pie
          title Investment Budget (THB) 
    "02 Prepare Proposal" : 45000000
    "03 Approved Proposal" : 25000000
    "04 Issue PO" : 50000000
    "05 Start Operation" : 30000000
```
### ตัวอย่างข้อมูลแสดงรายละเอียดงบโครงการการลงทุนในแต่ละสถานะ

### A. Filter & Summary

| Filter/Summary Item | Value |
| :--- | :--- |
| **Year** | 2025 |
| **Plant** | A |
| **Progress By Plant (A)** | 24.21% |
| **Summary: Preparing Proposal** | 11.14% |

---

### B. Proposal Items Tracking 

| Plant | Proposal Investment Item | Investment Budget (THB) | Approved Proposal (THB) | Remain Budget | Issue PO (THB) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| Plant_A | Project_01 | 20.50 M | 20.50 M | 0.00 M | 0.00 M |
| Plant_A| Project_02 | 3.50 M | 3.50 M | 0.00 M | 0.00 M |
| Plant_A | Project_03 | 3.00 M | 2.70 M | 0.30 M | 0.00 M |
| Plant_A | Project_04 | 2.10 M | 2.10 M | 0.00 M | 0.00 M |
| **Grand Total** | **5 รายการ** | **86.90 M** | **23.00 M** | **59.92 M** | **12.29 M** |

---

### C. SUMMARY TABLE: Total Amount by Status Stage

| Plant | 02 Prepare Proposal | 03 Approved Proposal | 04 Issue PO | 05 Start Operation | Totals Progress 2-5 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| A | 23.00 M | 12.70 M | 12.29 M | 2.00 M | 49.98 M |
| **Grand Total** | **23.00 M** | **12.70 M** | **12.29 M** | **2.00 M** | **49.98 M** |

##  Conclusion

**Corporate Investment Management System** ถูกพัฒนาขึ้นเพื่อยกระดับกระบวนการบริหารการลงทุนขององค์กรให้มีประสิทธิภาพสูงสุด โดยเปลี่ยนจากการจัดการแบบ Manual มาสู่ระบบ Digital เต็มรูปแบบ

**สิ่งที่ระบบนี้มอบให้:**
* **Centralized Data:** รวบรวมข้อมูลการลงทุนทั้งหมดไว้ในที่เดียว ง่ายต่อการสืบค้นและจัดการ
* **Streamlined Workflow:** ลดความซับซ้อนของขั้นตอนการขออนุมัติ (Approval Process) ช่วยให้งานเดินเร็วขึ้น
* **Real-time Decision:** ผู้บริหารสามารถติดตามสถานะและดูภาพรวมงบประมาณผ่าน Dashboard เพื่อตัดสินใจได้ทันที

โปรเจกต์นี้ไม่เพียงแค่ช่วยลดงานเอกสาร แต่ยังสร้างความโปร่งใส (Transparency) และความแม่นยำในการวางแผนทางการเงินของบริษัท
    
