# Requirements Traceability Matrix & Engineering Analysis — MSPFMS

## 1. Source Document Synthesis

### A. Software Requirements Specification (`SRS MSPFMS.pdf`)
- **Author / Institution**: Mayank Raj, TMSL (01.12.26)
- **Data Stores Defined**:
  - `D1`: Equipment Base Catalog
  - `D2`: Active Cell Site Inventory
  - `D3`: Audit History
  - `D4`: Maintenance & Service Logs
  - `D5`: Technician Task Assignments
  - `DS1`: Work Orders / Subscriber Records
  - `DS2` / `DS3`: Network & Inventory Data Stores
- **Survey Pain Points Identified (22 responses)**:
  - Poor network connectivity (57.1%), slow internet speed (52.4%), billing inaccuracies (38.1%), SIM issues (19%).
  - High demand for centralized web platform (59.1% Yes, 22.7% Maybe), online recharge & bill payment (45.5%), data balance & usage tracking (40.9%), expiry/limit alerts (54.5%), SIM & complaint tracking.

### B. Software Project Management Plan (`SPMP MSPFMS.pdf`)
- **Methodology**: V-Model (Requirements -> ADD -> DDD -> Implementation -> Unit/Integration/System/Acceptance Tests).
- **Critical Cross-Cutting Priorities**:
  1. Role-based Authentication, RBAC, Session Idle Timeout, and Security Audit Logging.
  2. Facility & Maintenance Scheduling with **zero double-booked technicians or cell sites/facilities** (automated overlap/clash detection), status lifecycle (`Scheduled`/`Open`, `Assigned`, `In Progress`, `On Hold`, `Completed`, `Cancelled`, `Emergency`), site/dispatch URL validation, and schedule exports (`CSV`, `ICS`, printable view).
  3. Real-time operational alerts and schedule-change notifications.
- **Project Scale**: Budget Rs. 2,46,000 | Effort 1,825 person-hours (5 persons × 365 hrs).

### C. Function Point & COCOMO Estimates (`FP MSPFMS.xlsx` & `COCOMO MSPFMS.xlsx`)
- **Unadjusted Function Points (UFP)**: `157` (9 External Inputs = 36, 6 External Outputs = 30, 5 External Inquiries = 20, 5 Internal Logical Files = 50, 3 External Interfaces = 21).
- **Value Adjustment Factor (VAF)**: `0.65 + 0.01 × 46 = 1.11` -> **Adjusted FP = `174.27`**.
- **Estimated SLOC** (LF = 60): `10,456.2` SLOC (`10.46 KLOC`).
- **Basic COCOMO (Organic)**: Effort `28.22 PM`, Development Time `8.90 months`, Staff Size `3`, Estimated Cost `Rs. 4,44,754.62`.

---

## 2. Requirements Traceability Matrix (RTM)

| SRS Ref | Requirement Group | Implemented Module | Page / Component | Backend / Database Support | Demo Verification Steps | Coverage Status |
|---|---|---|---|---|---|---|
| **3.2.1 / 3.2.1.1** | User Management & Authentication | Auth & User Governance | `LoginPage`, `RegisterPage`, `ForgotPasswordPage`, `ResetPasswordPage`, `EmailVerificationPage`, `AccessDeniedPage`, `UsersPage` | `profiles`, `user_roles`, Supabase Auth + salted WebCrypto SHA-256 demo hashing | 1. Sign in with any of the 6 role accounts or register a new user (defaults to `subscriber` + `pending_approval`). 2. Log in as MSP Admin to approve & assign roles. 3. Visit restricted route to verify Access Denied. | **Implemented (100%)** |
| **3.2.1.2** | Session Management & Idle Timeout | Auth Context & Session Guard | `AuthContext`, `SessionTimeoutBanner`, `SettingsPage` | Configurable idle timeout (`VITE_SESSION_IDLE_TIMEOUT_MINUTES`), localStorage/Supabase session | Set short timeout in Settings or wait past idle window; verify automatic expiration & re-auth prompt. | **Implemented (100%)** |
| **3.2.1.3** | Security Controls & Audit Logging | RBAC Engine & Activity Logs | `permissions.ts`, `UsersPage`, `SettingsPage`, `002_rls_policies.sql` | `activity_logs` table + PostgreSQL RLS policies (`current_app_role()`) | Perform login, failed login, asset transfer, or role change; inspect live Security & Activity Audit Log. | **Implemented (100%)** |
| **3.2.2 (D1)** | Equipment Base Catalog | Equipment Catalog Module | `EquipmentPage`, `EquipmentFormModal` | `equipment_catalog` table (`D1`) | Add a new BTS/Antenna model, edit unit cost/warranty, filter by category, check stock count by model. | **Implemented (100%)** |
| **3.2.2 (D2)** | Site & Facility Management | Sites & Facilities Module | `SitesPage`, `SiteDetailPage`, `SiteFormModal` | `sites` table (`D2`) + soft delete | Create/edit cell site, validate dispatch URL, inspect tabbed detail view (Assets, Work Orders, Audits, Leases/Utilities, Location map panel). | **Implemented (100%)** |
| **3.2.2 (D2)** | Asset Inventory & Movement | Asset Inventory Module | `InventoryPage`, `AssetFormModal`, `AssetTransferModal` | `assets` (`D2`), `asset_movements` | Register asset (blocks duplicate serial numbers), assign/transfer site with approval workflow, view movement audit trail. | **Implemented (100%)** |
| **3.2.2 (DS1/D5)** | Work Orders & Clash Detection | Work Orders & Technician Dispatch | `WorkOrdersPage`, `WorkOrderModal`, `WorkOrderCalendar`, `TechniciansPage` | `work_orders` (`DS1`), `work_order_history` (`D4`), `technicians` (`D5`), DB trigger `check_work_order_clash` | Attempt to book a technician or site/asset into an overlapping time slot; observe explicit conflict blocker. Create non-overlapping/emergency WO, update status, export `.ics` schedule. | **Implemented (100%)** |
| **3.2.2** | Site Leases & Utility Bills | Leases & Utilities Module | `LeasesPage`, `LeaseFormModal` | `site_leases`, `utility_bills` | Add lease, view upcoming expirations & overdue electricity bills, mark utility bill paid and observe status & notification update. | **Implemented (100%)** |
| **3.2.3 (D3)** | Field Audits | Field Audits Module | `AuditsPage`, `AuditRunnerModal` | `audits` (`D3`), `audit_items` | Schedule audit for a site, start checklist verification, mark missing/defective equipment, submit and approve audit. | **Implemented (100%)** |
| **3.2.3 (D4)** | Defective Assets & RMA Management | Defective Assets / RMA Module | `RmaPage`, `RmaModal` | `defective_assets` (`D4`), `rma_requests` | Report defective asset, raise linked RMA, advance workflow (`Reported` -> `Approved` -> `Sent to Vendor` -> `Resolved`) with live timeline & notifications. | **Implemented (100%)** |
| **3.2.3** | Vendors & Purchase Orders | Vendors & Procurement Module | `VendorsPage`, `PurchaseOrderModal` | `vendors`, `purchase_orders`, `purchase_order_items` | Add vendor, create multi-item PO (auto-calculates total), approve PO as MSP Admin/Manager, mark Received to auto-increment inventory assets. | **Implemented (100%)** |
| **3.2.4** | Subscriber Service & Portal | Subscriber Portal & Service Requests | `SubscriberPortalPage`, `ServiceRequestModal` | `subscriber_accounts`, `mobile_plans`, `recharge_transactions`, `service_requests`, `complaints` | Log in as Network Subscriber: view data/voice/SMS balance, run DEMO/SIMULATED recharge, submit complaint & service request, track status. | **Implemented (100%)** |
| **3.2.5** | Notifications & Alerts | Event-Driven Notification Center | `NotificationsPage`, `NotificationBell` | `notifications` | Create WO, update RMA, pay utility bill, or report defect; verify unread count increments and notification links to the record. | **Implemented (100%)** |
| **3.2.6** | Reporting & Analytics | Reports & Analytics + Dashboard | `ReportsPage`, `DashboardPage` | Derived live from all operational stores | Switch across 12 report types, filter by date/region/site/status, export downloadable CSV, export `.ics` schedule, or print report. | **Implemented (100%)** |
| **3.2.7 / 4.1** | Search, Filtering & Responsive UI | Global Search & Mobile Shell | `AppLayout`, `GlobalSearch`, `DataTable` | Client/DB cross-entity query | Search across Sites, Assets, Work Orders, Technicians, Audits, RMAs, Vendors, POs; verify mobile drawer & card views at 375px–1440px. | **Implemented (100%)** |
| **2.5 (Future)** | Predictive AI Maintenance & Native Offline App | — | — | — | Explicitly classified as Future Requirements in SRS §2.5 and deferred in SPMP §3.II. | **Deferred (Out of Scope)** |
