# POST-CONDITION TEST CASES FOR UC10 & UC16 (SECTION 5.1)
**Course:** Requirements Analysis and Design (RAD Sem01_2627)  
**Team:** Team F10 — SaigonBite Platform  
**Author:** Nguyễn Quang Tựu (`524H0136`) — Logistics & Reporting Lead  
**Test Runner:** `dotnet run --project Part_3/src/SaigonBite.csproj`

---

## 1. Test Case Derivation Principles
All test cases below are derived directly from the **Post-conditions** and **Exception Conditions** in Section 2.2:
- **UC10 (Deliver an order):** Order transitions to `Delivered`, proof of delivery and COD reconciliation are recorded, and immutable audit entries (`SCAN_PICKUP_SUCCESS`, `DELIVERY_SUCCESS_COD_RECONCILED`) are persisted; on 10-minute wait timeout, order transitions to `Delivery_Failed` with mandatory `failure_reason`.
- **UC16 (Produce management reports):** `ManagementReport` record (`REP_H01_*`) is compiled and persisted with accurate `TotalOrders` and `TotalRevenue` for the selected hub and date window.

---

## 2. Detailed Test Cases Matrix

| Test ID | Use Case & Traceability | Test Scenario & Input Data | Expected Result | Actual Result (`dotnet run`) | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **`TC_UC10_01`** | **UC10** — Post-conditions 1–3 (Normal Flow) | Shipper `SHP-01` scans pickup QR (`QR-ORD-001`) for `ORD-001` (`157,000 VND`), delivers to `45 Le Loi, D1`, uploads `pod_ord001.jpg`, and confirms delivery. | `DeliveryTask` `DT-001` completed; `Order #ORD-001` transitions to `Delivered`; COD reconciled and audit logs recorded. | `[AUDIT LOG] ... SCAN_PICKUP_SUCCESS` & `DELIVERY_SUCCESS_COD_RECONCILED`; `ORD-001` transitioned to `Delivered`. | **PASS** |
| **`TC_UC10_02`** | **UC10** — Exception (10-Min Wait Timeout) | Shipper waits 10 minutes at delivery location with unreachable customer and submits `RecordDeliveryFailure(orderId, reason, photoUrl)`. | `DeliveryTask` marked `Failed`; `Order` transitions to `Delivery_Failed` with mandatory failure reason and audit log `DELIVERY_FAILED_10MIN_TIMEOUT`. | Verified via `DeliveryController.RecordDeliveryFailure(...)` (`Delivery_Failed` + audit log). | **PASS** |
| **`TC_UC16_01`** | **UC16** — Post-conditions 1–2 (Normal Flow) | Hub Manager generates KPI management report for Hub `H01` over a 7-day window (`ReportController.GenerateReport("H01", start, end)`). | `ManagementReport` `REP_H01_*` persisted with `TotalOrders = 1` and `GrossRevenue = 157,000 VND`; audit log `GENERATE_MANAGEMENT_REPORT` recorded. | `[UI] Dashboard: ReportId=REP_H01_... | Hub=H01 | TotalOrders=1 | GrossRevenue=157,000 VND`. | **PASS** |
| **`TC_UC16_02`** | **UC16** — Post-condition 2 (PDF Export) | Hub Manager invokes `ReportController.ExportToPDF(reportId)` on compiled report `REP_H01_*`. | Returns `/exports/reports/REP_H01_*.pdf` and logs `EXPORT_REPORT_PDF` in `audit_logs`. | Export path `/exports/reports/REP_H01_*.pdf` verified via `ReportController.ExportToPDF(...)`. | **PASS** |
