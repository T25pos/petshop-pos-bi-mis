\# PetShop Management Information System (PetShop MIS)



A comprehensive Management Information System designed for a pet shop business. This project covers relational database design, business requirement analysis, Power BI data visualization, and a simulated Web Point of Sale (POS) interface.



\## Repository Structure



The repository is organized into the following main directories:



```text

petshop-mis/

├── database/       # Database source code (SQL scripts for schema creation, constraints, and sample data)

├── docs/           # System analysis documents, ERD diagrams, entity descriptions, and project reports

├── reports/        # Source files for Power BI dashboards and simulated Web POS interface

└── README.md       # Project overview and directory structure documentation

```



\## Directory Details



\### 1. `database/`

Contains all SQL source code required to build and manage the PetShop database:

\* \*\*Schema Definition (DDL):\*\* Scripts creating core tables (`SanPham\&DichVu`, `HoaDon`, `TonKho`, `PhieuNhapHang`, `PhieuGhiTieuHao`, `NhanVien`, `LichLamViec`, `KhachHang`) along with junction tables resolving many-to-many relationships (`PhanCongCaLam`, `ChiTietHoaDon`, `ChiTietNhapHang`, `ChiTietTieuHao`).

\* \*\*Data Integrity:\*\* Primary keys, foreign keys, and business rule constraints.

\* \*\*Sample Data (DML):\*\* Mock datasets used for testing queries, POS transactions, and BI reporting.



\### 2. `docs/`

Stores all documentation related to system analysis, design, and project reporting:

\* \*\*Requirement Analysis:\*\* Detailed breakdown of core workflows including retail sales, pet services, inventory tracking, restocking, material consumption, and staff shift scheduling.

\* \*\*System Diagrams:\*\* Entity-Relationship Diagrams (ERD) illustrating entity relationships and cardinalities.

\* \*\*Project Documentation:\*\* Data dictionaries, attribute specifications, and final project reports.



\### 3. `reports/`

Houses the source files for data analytics and operational simulation:

\* \*\*Power BI Dashboards (`.pbix`):\*\* Interactive visual reports tracking revenue, inventory levels, service material consumption, and operational KPIs.

\* \*\*Simulated Web POS:\*\* Frontend/source code simulating point-of-sale workflows for creating invoices and processing retail or service orders.



\## Key Business Features

\* \*\*Sales \& Service Management:\*\* Generate customer invoices covering both retail products and pet care services.

\* \*\*Inventory \& Consumption Tracking:\*\* Monitor stock levels, enforce minimum stock thresholds, manage restock receipts, and log product consumption during services.

\* \*\*Staff \& Customer Management:\*\* Maintain customer records, employee profiles, and weekly shift assignments.



