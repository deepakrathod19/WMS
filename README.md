# WMS
# PRAANA WMS — Warehouse Management System

> A modern Warehouse Management System designed for Goods Receipt, Inventory Organization, and Quality Assurance workflows.

---

# 📦 Overview

PRAANA WMS is a workflow-driven Warehouse Management System (WMS) built to manage the complete inbound warehouse process — from receiving supplier goods to final QA approval and warehouse storage management.

The system helps warehouse teams:

* Record incoming shipments
* Verify purchase and invoice documents
* Generate warehouse boxes
* Place inventory into racks and bins
* Run QA inspections
* Maintain complete product traceability

This repository contains:

* GRN (Goods Receipt Note) workflow prototype
* QA (Quality Assurance) workflow
* Warehouse storage logic
* Box management system
* Inventory traceability concepts
* Supporting process documentation

---

# 🚀 Main Modules

## 1️⃣ GRN Module (Goods Receipt Note)

The GRN Module is responsible for recording and processing incoming goods into the warehouse.

Whenever products arrive from suppliers, warehouse operators create a GRN to:

* verify quantities,
* validate shipment documents,
* organize products into boxes,
* assign rack locations,
* and prepare goods for QA inspection.

### ✅ Features

* Shipment-based GRN creation
* Manual GRN creation
* Purchase Order (PO) integration
* Vendor Tax Invoice (VTI) handling
* OCR document scanning
* Quantity mismatch detection
* Supply gap analysis
* Box generation system
* Rack placement workflow
* External warehouse support
* Cold-chain warehouse support

---

## 2️⃣ QA Module (Quality Assurance)

The QA Module begins after the GRN process is completed.

The QA team physically inspects received goods and verifies:

* packaging condition,
* labels,
* quantities,
* moisture exposure,
* seal integrity,
* and compliance documents.

Based on inspection results, goods are:

* Approved
* Rejected
* or placed on QA Hold

### ✅ Features

* GRN-linked QA workflow
* Document verification
* Product inspection
* Box-level inspection tracking
* QA approval/rejection system
* Inspection audit history
* QA dashboard management

---

# 🔄 Complete Workflow

```text
Goods Arrive
      ↓
Create GRN
      ↓
Select PO & VTI
      ↓
Verify Documents
      ↓
Run OCR Validation
      ↓
Generate Boxes
      ↓
Place Boxes Into Racks
      ↓
Submit GRN
      ↓
QA Inspection Starts
      ↓
Approve / Reject Goods
      ↓
Inventory Ready
```

---

# 📋 GRN Workflow Explained

## Step 1 — Company Details

Warehouse operators select:

* Purchase Order (PO)
* Vendor Tax Invoice (VTI)
* Warehouse Location

The system automatically loads:

* supplier details,
* consignee details,
* shipment references,
* and transaction information.

---

## Step 2 — Check Documents

The system verifies:

* Proforma Invoice (PI)
* Purchase Order (PO)
* Vendor Tax Invoice (VTI)
* Bill of Lading

OCR scanning is used to automatically extract document data and detect mismatches.

The system also performs:

* quantity comparison,
* fulfillment analysis,
* embargo warning checks.

---

## Step 3 — Store Goods

Products are converted into warehouse boxes using three packing methods:

| Type | Description                  |
| ---- | ---------------------------- |
| S1   | One Product → One Box        |
| S2   | One Product → Multiple Boxes |
| S3   | Multiple Products → One Box  |

Each box receives:

* unique Box ID,
* quantity tracking,
* and warehouse mapping.

---

## Step 4 — Place Goods

Warehouse staff place boxes into:

* racks,
* shelves,
* and storage bins.

The system tracks:

* rack occupancy,
* storage allocation,
* and warehouse utilization.

---

## Step 5 — Final Check & Submit

Before submission, the system reviews:

* products,
* documents,
* rack placement,
* warehouse details,
* and fulfillment status.

Once complete:

* the GRN status changes to `Pending QA`
* and the QA team is notified automatically.

---

# 🔍 QA Workflow Explained

## Step 1 — GRN Review

QA inspectors review:

* shipment details,
* quantities,
* supplier data,
* and rack locations.

---

## Step 2 — Document Verification

QA verifies:

* invoices,
* shipping documents,
* compliance documents,
* and warehouse records.

---

## Step 3 — Product Inspection

Each box is physically inspected for:

* carton damage,
* label accuracy,
* seal condition,
* moisture exposure,
* packaging quality.

Inspection results are recorded box-by-box.

---

## Step 4 — QA Decision

The QA supervisor makes the final decision:

| Status   | Meaning                 |
| -------- | ----------------------- |
| Approved | Goods cleared           |
| Rejected | Goods failed inspection |
| QA Hold  | Further review required |

---

# 🏭 Warehouse Support

The system supports multiple warehouse types:

## Internal Warehouses

* Company-owned warehouses
* Rack and bin tracking
* Internal inventory management

## External Warehouses

* Third-party warehouses
* Cold-chain warehouses
* Supplier warehouses

Additional compliance documents and storage information can also be recorded.

---

# 🤖 OCR-Based Verification

The system uses OCR (Optical Character Recognition) to:

* scan uploaded documents,
* extract important information,
* detect mismatches,
* reduce manual work,
* improve accuracy.

---

# 📊 Inventory Traceability

Every product can be tracked through:

```text
PO → VTI → GRN → Box → Rack → QA Status
```

This creates complete warehouse visibility and audit tracking.

---

# 🧱 System Design

The project demonstrates:

* warehouse workflow management,
* inventory organization,
* box generation logic,
* rack placement systems,
* QA workflows,
* operational traceability,
* and warehouse process visualization.

The HTML prototype includes:

* interactive workflow structures,
* GRN hierarchy,
* QA states,
* rack mappings,
* and inventory data simulation.

---

# 📁 Repository Structure

```text
/
├── PRAANA_v12_QAReady.html
├── GRN_Module_User_Guide.pdf
├── QA_Module_User_Guide.pdf
└── README.md
```

---

# 👥 Target Users

This system is designed for:

* Warehouse Operators
* QA Inspectors
* Warehouse Supervisors
* Logistics Teams
* Inventory Controllers
* Operations Managers
* Pharmaceutical & Supply Chain Businesses

---

# ✅ Business Benefits

* Reduces inventory errors
* Improves warehouse accuracy
* Provides complete product traceability
* Speeds up receiving operations
* Automates document verification
* Strengthens QA control
* Supports cold-chain logistics
* Improves operational transparency

---

# 📌 Current Status

### Completed Modules

* ✅ GRN Module
* ✅ QA Module

### Current Prototype Includes

* Workflow simulation
* Box management
* Rack placement
* QA inspection logic
* Warehouse status handling
* Product traceability structure

---

# 🔮 Future Enhancements

Planned future improvements may include:

* Barcode scanning
* RFID integration
* Dispatch module
* Real-time dashboards
* Mobile warehouse application
* Analytics & reporting
* Role-based access control
* Multi-warehouse synchronization

---

# 🏁 Conclusion

PRAANA WMS is designed to simplify and digitize warehouse receiving and quality assurance operations.

The system combines:

* warehouse workflow management,
* inventory organization,
* document verification,
* and QA inspection

into one integrated operational platform.

This repository demonstrates the business logic, workflow structure, and operational concepts behind the PRAANA Warehouse Management System.
