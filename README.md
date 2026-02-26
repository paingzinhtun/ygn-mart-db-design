# 🛒 YGN Mart - Enterprise E-Commerce Database Design

*(Scroll down for Myanmar translation / မြန်မာဘာသာဖြင့် ဖတ်ရှုရန် အောက်သို့ဆင်းပါ 👇)*

## 📌 Project Overview
A complete, production-ready relational database design for a multi-vendor e-commerce platform. This project demonstrates the full Database Software Development Life Cycle (SDLC) from conceptual requirements to physical PostgreSQL implementation.

## 🏗️ Architecture & Engineering Decisions

### Phase 1: Conceptual Design
Identified 8 core entities to handle real-world e-commerce complexity:
* **Separation of Concerns:** Isolated `User` from `Address` to allow a single customer to maintain multiple shipping locations (Home, Office, etc.) without data duplication.
* **Catalog Management:** Separated `Brands` and `Categories` from `Products` to ensure referential integrity.

### Phase 2: Logical Design (The Snapshot Pattern)
* **Historical Accuracy:** Implemented a **Data Snapshot Pattern** in the `Orders` and `Order_Items` tables. 
* *Why?* If a user updates their home address or a product's price changes in the future, historical order records must remain immutable. The system copies the `shipping_address` and `unit_price` at the exact moment of transaction.

### Phase 3: Physical Design (Data Integrity & Safety)
Built using **PostgreSQL** with strict enforcement of data types and constraints:
1. **Precision Math:** Used `DECIMAL(10,2)` for all monetary values to prevent floating-point calculation errors.
2. **The Inventory "Kill Switch":** Implemented `CHECK (stock_qty >= 0)` on the `Products` table. This database-level constraint acts as an absolute safeguard, preventing the system from ever selling more inventory than it physically has, even if frontend/backend bugs occur.
3. **Cascading Rules:** Used `ON DELETE RESTRICT` for Brands/Categories to prevent accidental deletion of active catalog items.

## 🚀 How to Run

1. Ensure PostgreSQL is installed and running.
2. Connect to your database using `psql` or pgAdmin.
3. Execute the scripts in the `/sql` directory in order:
   - Run `sql/01_ddl_schema.sql` to build the architecture.
   - Run `sql/02_dml_seed_data.sql` to populate the mock enterprise data.
   - Run `sql/03_analytics.sql` to test the constraints and view business reports.

## 🛠️ Tech Stack
* **Database:** PostgreSQL
* **Concepts:** 3NF Normalization, Referential Integrity, Data Snapshotting, Table Constraints, Indexing.

---

# 🛒 YGN Mart - Enterprise E-Commerce Database Design (မြန်မာဘာသာ)

## 📌 ပရောဂျက် အကျဉ်းချုပ်
Multi-vendor E-commerce platform တစ်ခုအတွက် လက်တွေ့လုပ်ငန်းခွင်သုံး (Production-ready) Relational Database Design အပြည့်အစုံ ဖြစ်ပါတယ်။ ဒီပရောဂျက်မှာ Conceptual Requirement တွေကနေစပြီး PostgreSQL သုံးပြီး Physical အကောင်အထည်ဖော်တဲ့အထိ Database Software Development Life Cycle (SDLC) အဆင့်ဆင့်ကို လက်တွေ့ပြသထားပါတယ်။

## 🏗️ တည်ဆောက်ပုံ (Architecture) နှင့် Engineering ပိုင်းဆိုင်ရာ ဆုံးဖြတ်ချက်များ

### အဆင့် ၁ - Conceptual Design
လက်တွေ့ e-commerce အခက်အခဲတွေကို ဖြေရှင်းဖို့ Core Entity (၈) ခုကို ခွဲခြားသတ်မှတ်ထားပါတယ်-
* **Separation of Concerns:** Customer တစ်ယောက်တည်းက လိပ်စာအမျိုးမျိုး (အိမ်၊ ရုံး စသည်) ကို Data ထပ်နေတာမျိုး (Data duplication) မရှိဘဲ အသုံးပြုနိုင်အောင် `User` နဲ့ `Address` ကို သီးသန့်ခွဲထုတ်ထားပါတယ်။
* **Catalog Management:** Referential Integrity မှန်ကန်စေဖို့ `Brands` နဲ့ `Categories` တွေကို `Products` ကနေ သီးသန့်ခွဲထုတ်ထားပါတယ်။

### အဆင့် ၂ - Logical Design (Snapshot Pattern အသုံးပြုခြင်း)
* **Historical Accuracy:** `Orders` နဲ့ `Order_Items` Table တွေမှာ **Data Snapshot Pattern** ကို သုံးထားပါတယ်။
* *ဘာကြောင့်သုံးတာလဲ?* အကယ်၍ User က နောက်ပိုင်းမှာ သူ့ရဲ့အိမ်လိပ်စာကို ပြောင်းလိုက်တာပဲဖြစ်ဖြစ်၊ Product ဈေးနှုန်းတွေ ပြောင်းသွားတာပဲဖြစ်ဖြစ်၊ အရင်ဝယ်ခဲ့တဲ့ Order History တွေက လိုက်ပြောင်းသွားလို့ မရပါဘူး (Immutable ဖြစ်ရပါမယ်)။ ဒါကြောင့် ဝယ်ယူတဲ့အချိန်က အချက်အလက်အစစ်အမှန်ဖြစ်တဲ့ `shipping_address` နဲ့ `unit_price` ကို အတိအကျ ကူးယူသိမ်းဆည်း (Copy) ထားတဲ့စနစ် ဖြစ်ပါတယ်။

### အဆင့် ၃ - Physical Design (Data အမှားအယွင်းကင်းစင်ရေးနှင့် လုံခြုံမှု)
Data အမျိုးအစား (Data types) တွေနဲ့ စည်းကမ်းချက် (Constraints) တွေကို တင်းကျပ်စွာ သတ်မှတ်ဖို့ **PostgreSQL** ကို အသုံးပြုတည်ဆောက်ထားပါတယ်-
1. **Precision Math:** တွက်ချက်မှုတွေမှာ ဒသမကိန်း (Floating-point) အမှားတွေ မဖြစ်စေဖို့ ငွေကြေးဆိုင်ရာ တန်ဖိုးတွေအားလုံးအတွက် `DECIMAL(10,2)` ကို အသုံးပြုထားပါတယ်။
2. **Inventory "Kill Switch":** `Products` Table မှာ `CHECK (stock_qty >= 0)` ဆိုတဲ့ Constraint ကို ထည့်သွင်းထားပါတယ်။ ဒါဟာ Frontend/Backend မှာ Bug တက်ပြီး ပစ္စည်းမရှိဘဲ ရောင်းမိတာမျိုး လုံးဝမဖြစ်စေဖို့ Database Level ကနေ အသေအချာ တားဆီးပေးထားတဲ့ စနစ် (Absolute safeguard) ဖြစ်ပါတယ်။
3. **Cascading Rules:** အသုံးပြုနေဆဲ Catalog Item တွေကို မှားယွင်းဖျက်မိတာမျိုး မဖြစ်စေဖို့ Brands/Categories တွေမှာ `ON DELETE RESTRICT` ကို အသုံးပြုထားပါတယ်။

## 🚀 အသုံးပြုနည်း

၁။ ကွန်ပျူတာမှာ PostgreSQL ကို Install လုပ်ပြီး Run ထားပါ။
၂။ `psql` သို့မဟုတ် pgAdmin ကိုသုံးပြီး Database သို့ ချိတ်ဆက်ပါ။
၃။ `/sql` Folder ထဲက Script တွေကို အောက်ပါအစီအစဉ်အတိုင်း Run ပါ-
   - Table တွေတည်ဆောက်ဖို့ `sql/01_ddl_schema.sql` ကို Run ပါ။
   - Sample Data တွေထည့်သွင်းဖို့ `sql/02_dml_seed_data.sql` ကို Run ပါ။
   - Constraint တွေကို စမ်းသပ်ဖို့နဲ့ Business Report တွေကြည့်ဖို့ `sql/03_analytics.sql` ကို Run ပါ။

## 🛠️ အသုံးပြုထားသော နည်းပညာများ (Tech Stack)
* **Database:** PostgreSQL
* **Concepts:** 3NF Normalization, Referential Integrity, Data Snapshotting, Table Constraints, Indexing.