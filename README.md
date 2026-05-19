# 🛵 Swiggy Food Delivery App — Manual Testing Project
 
![Testing](https://img.shields.io/badge/Testing-Manual-orange) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen) ![Defects](https://img.shields.io/badge/Defects%20Found-2-red) ![Test Cases](https://img.shields.io/badge/Test%20Cases-46-blue) ![Domain](https://img.shields.io/badge/Domain-Food%20Delivery-yellow)
 
---
 
## 📌 Project Overview
 
| Field | Details |
|---|---|
| **Application Under Test** | Swiggy — Food Delivery Web Application |
| **Application URL** | https://www.swiggy.com |
| **Testing Type** | Manual Testing |
| **Project Type** | Independent QA Portfolio Project |
| **Tester** | Sai Khatake |
| **Test Period** | May 2026 |
| **Total Test Cases** | 46 |
| **Total Defects Found** | 2 |
| **Test Environment** | Chrome Browser, Windows 10, Pune Location |
 
---
 
## 🎯 Objective
 
To validate the functional correctness, usability, and stability of the Swiggy food delivery web application through structured manual testing covering core user flows from Login to Checkout.
 
---
 
## 🔍 Scope
 
### ✅ Modules Tested
- Login & Authentication
- Location Detection & Restaurant Search
- Restaurant Listing & Filters
- Menu & Item Details
- Cart Management *(Add / Remove / Quantity)*
- Offers & Coupon Validation
- Checkout & Address Management
- Session Management & Logout
- Responsive / Mobile View *(Chrome DevTools)*
### ❌ Out of Scope
- Swiggy Instamart
- Swiggy One Subscription
- Live Order Tracking
- Payment Gateway Execution
- Swiggy Genie
---
 
## 🧪 Testing Types Performed
 
| Testing Type | Test Cases | Purpose |
|---|---|---|
| Smoke Testing | 7 | Verify critical paths before full execution |
| Functional Testing | 18 | Validate each feature against expected behaviour |
| Integration Testing | 8 | Validate module-to-module data flow |
| Regression Testing | 7 | Re-verify stable areas |
| Ad Hoc Testing | 6 | Unscripted edge case & stress testing |
| **Total** | **46** | |
 
---
 
## 🛠️ Test Design Techniques Used
 
- **Boundary Value Analysis (BVA)** — Cart quantity (1, 5, max), Coupon minimum order (₹198, ₹199, ₹200)
- **Equivalence Partitioning (EP)** — Valid/Invalid login credentials, coupon codes
- **Error Guessing** — Empty fields, special characters, rapid button clicks
- **State Transition Testing** — Order status flow
- **Decision Table Testing** — Filter combinations (Veg + Rating + Offers)
---
 
## 🐛 Defects Found
 
### BUG_01 — Cart Maximum Quantity Limit Not Enforced
 
| Field | Details |
|---|---|
| **Bug ID** | BUG_01 |
| **Test Case ID** | TC_FUNC_12 |
| **Module** | Cart Management |
| **Summary** | Maximum quantity limit not enforced — '+' button never disables |
| **Severity** | Medium |
| **Priority** | High |
| **Status** | Open |
 
**Steps to Reproduce:**
1. Login to Swiggy and navigate to any restaurant menu page
2. Add any item to cart (quantity = 1)
3. Continuously click the '+' button to increase quantity
4. Observe whether the '+' button disables or a warning appears at maximum limit
**Expected Result:**
- Quantity should reach a maximum allowed value
- The '+' button should be disabled OR a warning message should be displayed at the boundary (BVA max qty)
**Actual Result:**
- The '+' button never disables
- No maximum quantity limit is enforced
- No warning or error message is shown
- Cart quantity can be increased indefinitely with no boundary validation
**Technique Applied:** Boundary Value Analysis (BVA) — Max boundary
 
**Impact:** Users can add unrealistic quantities of food items with no system-level restriction, which can cause order processing issues on the backend.
 
---
 
### BUG_02 — Inconsistent Cart State Across Duplicate Browser Tabs
 
| Field | Details |
|---|---|
| **Bug ID** | BUG_02 |
| **Test Case ID** | TC_ADHOC_04 |
| **Module** | Cart Management |
| **Summary** | Duplicating browser tab loads different restaurant menu and shows inconsistent cart state across tabs |
| **Severity** | Medium |
| **Priority** | Medium |
| **Status** | Open |
 
**Steps to Reproduce:**
1. Login to Swiggy and navigate to a restaurant menu page in Tab 1
2. Duplicate Tab 1 using Ctrl+Shift+K or right-click → Duplicate Tab
3. Observe Tab 2 content
4. In Tab 1, click 'Add' on Item A (e.g., Veg Burger ₹99)
5. Switch to Tab 2 and click 'Add' on the same Item A without refreshing
6. Check cart state in both Tab 1 and Tab 2
**Expected Result:**
- Tab 2 should load the same restaurant menu page as Tab 1
- Cart state should remain consistent across both tabs
- Cart should show Veg Burger quantity = 2 (both adds counted) OR = 1 (deduplication) — either outcome acceptable IF consistent across both tabs
**Actual Result:**
- Step 2 Fail: Tab 2 displayed a different food item/menu instead of the same restaurant page
- Step 5 Fail: Both tabs showed different cart items
- Step 6 Fail: Cart state was inconsistent across tabs — defect confirmed
**Technique Applied:** Ad Hoc Testing — Multi-tab stress test / session state validation
 
**Impact:** Inconsistent session/cart state across tabs can confuse users and potentially lead to incorrect orders being placed or cart data loss.
 
---
 
## 📊 Test Execution Summary
 
| Metric | Count |
|---|---|
| Total Test Cases Written | 46 |
| Total Test Cases Executed | 46 |
| Total Passed | 43 |
| Total Failed | 3 |
| Total Defects Found | 2 |
| Pass Percentage | 93.4% |
| Defect Density | 2 defects / 46 test cases |
 
---
 
## 📁 Project Files
 
| File | Description |
|---|---|
| `Swiggy_Test_Cases.xlsx` | All 46 test cases across 5 testing types |
| `Swiggy_Test_Plan.xlsx` | Complete test plan with all 17 sections |
| `Swiggy_RTM.xlsx` | Requirement Traceability Matrix — 9 requirements mapped to 46 test cases |
| `README.md` | This file — Project overview and defect report |
 
---
 
## 🌐 Test Environment
 
| Component | Details |
|---|---|
| **Browser** | Google Chrome (Latest Stable) |
| **OS** | Windows 10 |
| **Device** | Laptop |
| **Mobile Testing** | Chrome DevTools — 375×812 viewport (iPhone SE) |
| **Location** | Pune, Maharashtra |
| **Network** | Wi-Fi Broadband |
 
---
 
## 📋 RTM Summary
 
| Total Requirements | Total Covered | Not Covered | Coverage % |
|---|---|---|---|
| 9 | 9 | 0 | 100% |
 
---
 
## 👤 About the Tester
 
**Sai Khatake**
QA Tester | QSpiders Trained | Pune, Maharashtra
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-saikhatake-blue)](https://linkedin.com/in/saikhatake)
[![GitHub](https://img.shields.io/badge/GitHub-Saikhatake-black)](https://github.com/Saikhatake)
 
---
 
> *This is an independent QA portfolio project created for skill demonstration purposes. Swiggy is a publicly accessible web application tested as an end user.*
