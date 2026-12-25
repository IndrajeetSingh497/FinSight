FinSight – Intelligent Financial Operations & Control Platform

**Project documentation | Portfolio / proof of concept**

| Project attribute | Details |
|---|---|
| Business domain | Accounts Payable, Procurement, Vendor Management and Finance Operations |
| Solution type | Workflow automation, invoice validation, exception management and business intelligence |
| Automation | n8n |
| Database | PostgreSQL |
| Document extraction | Ollama with Qwen local language model |
| Reporting and semantic model | Microsoft Power BI, Power Query and DAX |
| Runtime environment | Docker Desktop |
| Primary users | Accounts Payable, Procurement, Finance Controllers, Vendor Management and Operations Management |
| Project status | Workflows and defined test scenarios implemented and tested; Power BI report and semantic model included in the supplied PBIP project |

> **Scope and evidence note:** This is a portfolio/proof-of-concept description based on the implementation details discussed and the supplied Power BI project archive. The archive contains a Power BI Project (PBIP) report and semantic model; it does not contain the n8n workflow export files. The workflow section below therefore reserves space for screenshots, exported workflow JSON and node-level documentation. Test outcomes described here are controlled project tests, not independently verified production results or company-wide savings.

---

## 1. Project overview

The project demonstrates an end-to-end process for receiving supplier invoices, extracting structured information from invoice documents, validating invoice details against procurement reference data, recording exceptions, supporting human-led resolution and presenting operational information through Power BI.

The solution separates three responsibilities:

1. **Automation and process orchestration:** n8n coordinates invoice intake, document extraction, validation, exception creation and resolution activities.
2. **Transactional data management:** PostgreSQL stores supplier, purchase order, goods receipt, invoice, validation and exception information.
3. **Business intelligence:** Power BI models the operational data and presents measures and report pages for monitoring invoice processing, validation outcomes, exception workload and procurement/vendor indicators.

The objective is not to let an AI model approve invoices. The local language model assists with extracting information from unstructured invoice documents. Deterministic validation rules and reference-data checks are used to assess the extracted values. Exceptions requiring judgement or corrected documents remain subject to human review.

## 2. Business context and problem addressed

Industrial services and engineering companies routinely purchase materials, consumables, equipment and subcontracted services from external vendors. Supplier invoices must be checked against the relevant purchase order (PO), goods receipt note (GRN), vendor master and applicable tax/commercial information before they are treated as ready for further approval and payment processing.

Where these checks rely on email, spreadsheets and manual review, common operational risks include:

- Repetitive manual entry of invoice details.
- Incorrect vendor, GSTIN or purchase-order references.
- Differences between ordered, received and invoiced quantities.
- Unit-price or invoice-value discrepancies.
- Duplicate invoice submissions.
- Invoices received from inactive or unrecognized vendors.
- Missing supporting procurement records.
- Limited visibility into why an invoice failed validation.
- Delayed follow-up on unresolved exceptions.
- Difficulty producing a consistent audit trail and management-level view.

The project addresses these risks by standardizing invoice intake, applying repeatable validation rules, recording failed checks with reasons, supporting a controlled correction process and making the resulting operational data available for analysis.

**Important:** The system identifies and records conditions requiring attention. A flagged amount is a discrepancy or exposure for investigation; it is not automatically a confirmed loss or a saving.

## 3. Intended users and decisions supported

| User / stakeholder | Information of interest | Decisions or actions supported |
|---|---|---|
| Accounts Payable (AP) team | Invoice status, validation results, missing references, duplicate flags and exception details | Review invoices, request corrections, hold further processing where required and prioritize work |
| Procurement team | PO status, vendor compliance, ordered versus received quantities and procurement-related exceptions | Verify PO details, coordinate with suppliers and investigate quantity or commercial mismatches |
| Stores / receiving team | GRN and receipt status, ordered versus received quantity | Confirm receipt records and investigate incomplete or missing goods receipts |
| Vendor Management | Active/inactive vendor status, vendor-level validation failures and GSTIN consistency | Review vendor master data and coordinate vendor record corrections |
| Finance Controller | Current invoice value, exception exposure, validation outcomes and resolution status | Monitor control exceptions and review whether invoices have adequate supporting evidence |
| Operations / Finance Management | Invoice volumes, status distribution, exception priorities, ageing and trends | Allocate resources, identify recurring process issues and monitor operational control performance |

The dashboard is a decision-support layer. It does not replace invoice approval authority, accounting policy, tax advice, supplier communication or payment authorization.

## 4. End-to-end solution architecture

```text
Supplier invoice received by email
              |
              v
       Gmail / n8n trigger
              |
              v
     PDF/document extraction
              |
              v
   Ollama + Qwen local LLM
   Structured field extraction
              |
              v
  Normalized invoice information
              |
              v
 PostgreSQL reference-data checks
   Vendor | PO | GRN | Rule master
              |
              v
 Deterministic invoice validation
              |
        +-----+------+
        |            |
        v            v
   Validation     Exception record
   successful     created and logged
        |            |
        v            v
 Further AP       Human review /
 processing       resolution form
                     |
                     v
             Corrected document /
             resolution decision
                     |
                     v
              Revalidation
                     |
                     v
        PostgreSQL operational records
                     |
                     v
       Power BI semantic model and report
                     |
                     v
       Finance / Procurement decisions
```

### Technology responsibilities

| Technology | Responsibility in this solution |
|---|---|
| n8n | Connects triggers, document processing, database operations and resolution steps into repeatable workflows |
| Gmail integration | Acts as the invoice intake channel in the implemented intake workflow |
| Ollama | Runs the language model locally rather than requiring a paid hosted LLM API |
| Qwen | Assists with extracting invoice fields from document content into a structured format |
| PostgreSQL | Stores structured operational and reference data and supports SQL-based lookups and validation |
| Docker Desktop | Runs the local containerized environment used for n8n and PostgreSQL |
| Power Query | Connects to PostgreSQL and applies data preparation steps in the Power BI model |
| Power BI | Provides the semantic model, DAX measures, report visuals, filters and management-facing analysis |
| DAX | Calculates business measures under the current report filter context |

## 5. Workflow implementation

The four n8n workflows form the operational process. Insert the final workflow screenshots and exported workflow JSON references in the spaces below.

### 5.1 Reference Data Import

**Purpose:** Load and maintain the reference information required by invoice validation.

**Reference data includes:**
- Vendor master records.
- Purchase order records.
- Goods receipt records.

**Business role:** Validation depends on reliable reference data. The workflow makes the relevant vendor, PO and GRN information available to the invoice-processing workflow.

**Evidence / screenshot:**  
`[Insert Reference Data Import workflow screenshot here]`

**Workflow export / file reference:**  
`[Insert exported workflow JSON filename or repository link here]`

**Key nodes and configuration:**  
`[Document source, mapping, data-cleaning, database insert/update and error-handling nodes here]`

### 5.2 Gmail Invoice Intake

**Purpose:** Receive supplier invoice documents and prepare structured invoice data for validation.

**Implemented process:**
1. Gmail trigger detects an incoming invoice email.
2. The workflow obtains the attached invoice PDF.
3. Document content is extracted for processing.
4. Ollama/Qwen assists with extracting invoice fields.
5. The extraction output is constrained to a structured format so that downstream processing receives predictable fields.
6. The workflow passes the structured information to the invoice-processing stage.

**Typical extracted fields:** Supplier/vendor details, invoice number, invoice date, PO reference, taxable amount, GST amount, invoice total, quantities and unit prices where present in the document.

**Control principle:** Extracted values are not treated as proof that the invoice is correct. They must be checked against the reference data and validation rules. Missing or uncertain information should remain missing/flagged rather than being invented.

**Evidence / screenshot:**  
`[Insert Gmail Invoice Intake workflow screenshot here]`

**Workflow export / file reference:**  
`[Insert exported workflow JSON filename or repository link here]`

**Key nodes and configuration:**  
`[Document Gmail trigger, attachment handling, PDF extraction, Ollama/Qwen prompt and structured-output validation here]`

### 5.3 Invoice & Exception Management

**Purpose:** Apply the validation framework, record results and create exception records when a check fails.

**Main activities:**
- Retrieve vendor, PO and GRN reference information.
- Check invoice data against applicable validation rules.
- Store individual validation outcomes.
- Determine invoice processing status.
- Create exception records for failed controls.
- Record exception priority, department and status where configured.

**Evidence / screenshot:**  
`[Insert Invoice & Exception Management workflow screenshot here]`

**Workflow export / file reference:**  
`[Insert exported workflow JSON filename or repository link here]`

**Key nodes and configuration:**  
`[Document database lookups, validation logic, status routing, exception creation and audit logging here]`

### 5.4 Exception Resolution

**Purpose:** Allow an employee to review an exception, record a decision and submit supporting information or a corrected invoice for revalidation.

**Implemented resolution information includes:**
- Exception ID.
- Resolution decision.
- Comments.
- Employee information.
- Supporting document reference.
- Corrected invoice PDF where applicable.

**Main activities:**
1. Employee opens the resolution form.
2. The workflow looks up the relevant exception.
3. The employee's decision and supporting information are saved.
4. The resolution record and exception status are updated.
5. Where a corrected invoice is supplied, it is processed through invoice validation again.
6. The original/corrected invoice relationship and resolution history are retained in the data model.

**Evidence / screenshot:**  
`[Insert Exception Resolution workflow screenshot here]`

**Workflow export / file reference:**  
`[Insert exported workflow JSON filename or repository link here]`

**Key nodes and configuration:**  
`[Document form, exception lookup, save resolution, update exception, corrected-document handling and revalidation nodes here]`

---

## 6. Validation framework and business meaning

The validation engine evaluates individual controls and records the outcome of each check. This makes the result explainable: the team can see which rule passed, which rule failed and the reason for the failure.

The project test scenarios discussed include the following validation categories. The exact active rule catalogue should be maintained in `validation_rule_master`.

| Validation category / rule | Business meaning | Typical validation logic | Why it matters |
|---|---|---|---|
| `DUPLICATE_INVOICE` | Detects a repeated invoice submission | Compare normalized vendor identity and invoice reference, with additional attributes such as date/amount where configured | Reduces the risk of processing the same supplier claim more than once |
| `VENDOR_NOT_FOUND` | Vendor is absent from the vendor master | Check whether the invoice vendor reference maps to a known `vendor_id` | Prevents an unrecognized supplier record from passing silently |
| `VENDOR_INACTIVE` | Vendor exists but is not active | Check vendor master status against the permitted active status | Identifies invoices requiring vendor-status review |
| `GSTIN_MISMATCH` | GSTIN in invoice does not match the vendor master | Compare normalized invoice GSTIN with the registered vendor GSTIN | Helps identify supplier identity or tax-registration inconsistencies |
| `PO_NOT_FOUND` | Referenced PO cannot be located | Look up the invoice PO reference in `po_register` | Ensures an invoice has a traceable purchase reference |
| `PO_VENDOR_MISMATCH` | PO belongs to a different vendor | Compare the PO's `vendor_id` with the invoice vendor's `vendor_id` | Detects invoices linked to an unrelated purchase order |
| `PO_NOT_APPROVED` | PO is not in an approved state | Check the PO status against the allowed approved status | Helps prevent processing against an unapproved order |
| `PRICE_MISMATCH` | Invoice unit price differs from PO unit price | Compare invoice unit price with the corresponding PO unit price, applying configured tolerance if one exists | Identifies commercial discrepancies requiring review |
| `GOODS_NOT_RECEIVED` | Invoice quantity is not supported by goods receipt information | Compare invoiced quantity with received quantity recorded in GRN | Helps prevent payment for quantities not evidenced as received |
| `GST_CALCULATION_ERROR` | Calculated GST does not agree with the invoice tax amount | Recalculate expected GST from taxable amount and applicable rate, then compare with invoice GST | Detects tax arithmetic inconsistencies |
| `TAXABLE_AMOUNT_MISMATCH` | Invoice taxable amount does not agree with its underlying line calculations or expected amount | Recalculate line-level taxable value using quantity and unit price, then compare with the invoice taxable amount | Identifies arithmetic or line-value differences |
| Mandatory-field checks | Required invoice information is absent | Check required fields for null, blank or invalid values | Prevents incomplete records from appearing complete |

**Tolerance and tax note:** A production rule must define its rounding policy, tolerance, tax treatment and handling of partial receipts. Do not assume a tolerance or tax rule that is not explicitly configured in the validation-rule master or business specification.

### Three-way matching

Three-way matching is the reconciliation of three business documents:

1. **Purchase Order (PO):** What the company ordered and the agreed commercial terms.
2. **Goods Receipt Note (GRN):** What the company recorded as received.
3. **Supplier Invoice:** What the supplier is requesting payment for.

For a simple quantity/price example:

| Attribute | Purchase Order | GRN | Supplier invoice |
|---|---:|---:|---:|
| Quantity | 100 | 100 received | 100 billed |
| Unit price | ₹500 | Not normally the price authority | ₹500 billed |

The quantity and price checks are consistent in this example. The vendor, PO approval, tax and duplicate checks still need to be considered separately.

A simple variance calculation is:

`Quantity variance = Invoiced quantity - Received quantity`

`Unit-price variance = Invoice unit price - PO unit price`

`Line-value variance = (Invoice quantity × Invoice unit price) - (Expected quantity × PO unit price)`

The exact rule must define whether partial receipts, split deliveries, approved price changes and configured tolerances are allowed.

---

## 7. Power BI report: pages, KPIs and decisions

The supplied PBIP archive contains four report pages and a semantic model. The descriptions below are based on the visuals and measures in that project.

### 7.1 Executive Overview

**Audience:** Finance managers, AP leads, finance controllers and senior operations management.

**Purpose:** Provide a consolidated view of the current invoice population, invoice status, current invoice value, open exceptions and high-level trends.

| Visual / KPI in report | What it communicates | Business use |
|---|---|---|
| Total Business Invoices | Distinct invoice chains counted using the latest record in each valid chain | Understand the number of current business invoices without counting every corrected version as a separate invoice |
| Validated Invoices | Latest invoice records with `VALIDATED` status | Monitor how many current invoices have passed validation |
| Open Exceptions | Count of exceptions with open status under the measure's definition | Understand unresolved control workload |
| Current Invoice Value (INR only when safe) | Current value from the latest invoice record, displayed only when the currency-quality conditions allow an INR total | Review invoice value without silently combining unknown or mixed currencies |
| Monthly Invoice Processing | Dated current invoices grouped by year-month | Monitor invoice volume trend where invoice dates are valid |
| Monthly Business Invoice Value | Current invoice value by month, subject to currency-safe logic | Observe monthly value movement where currency is reliable |
| Invoice Status Distribution | Distribution of current invoice chains by invoice status | See the composition of the invoice population |
| Exceptions by Priority | Exception count grouped by priority | Identify the priority mix of unresolved/recorded exceptions |
| Invoice Register Summary | Invoice number, vendor, invoice date, current value, status and PO reference | Investigate individual invoice records |
| Vendor, Reporting Currency, Invoice Status and Invoice Date slicers | Filter the report population | Narrow analysis to a supplier, status, currency or date period |

**Decisions supported:**
- Which invoices require immediate AP review?
- Is the current invoice population mainly validated or still in an exception state?
- Are invoice volumes or values changing over time?
- Which priority group contains the largest exception workload?
- Can the current invoice value safely be represented as INR?

### 7.2 Invoice Validation

**Audience:** Accounts Payable analysts, procurement analysts, finance controllers and process owners.

**Purpose:** Show how individual validation controls are performing and which vendors or rules contribute to failed checks.

| Visual / KPI in report | What it communicates | Business use |
|---|---|---|
| Total Checks | Count of validation-result records in the current filter context | Understand the volume of checks performed |
| Passed Checks | Count of validation results with passed status | Monitor successful control outcomes |
| Failed Checks | Count of validation results with failed status | Identify the volume of failed control outcomes |
| Validation Pass Rate | Passed validation checks divided by total validation checks | Monitor the share of checks passing |
| Passed vs Failed by Check | Passed and failed counts for each check name | Identify controls with comparatively more failures |
| Validation Failures Over Time | Failed checks grouped by check date | Identify changes or recurring patterns in failures |
| Failed Checks by Vendor | Failed validation checks grouped by vendor | Identify suppliers associated with repeated control failures |
| Top Validation Failure Reasons | Failed checks grouped by failure reason | Prioritize recurring data or process issues |
| Validation Check Detail | Invoice number, vendor, check name, status and failure reason | Trace a failure to the relevant invoice and control |
| Date, Validation Status, Vendor and Check Name slicers | Filter validation analysis | Focus review on a period, vendor or control |

**Decisions supported:**
- Which validation rules fail most often?
- Which vendors are associated with more failed checks?
- Are failures increasing or decreasing over time?
- Which invoices need investigation and what is the recorded failure reason?
- Should a recurring issue be addressed through vendor communication, reference-data correction or process-control review?

**Interpretation caution:** Validation pass rate is a check-level metric. It is not the same as the percentage of invoices fully validated. One invoice can generate multiple check records.

### 7.3 Exception & Risk Analysis

**Audience:** AP supervisors, procurement leads, exception owners, finance controllers and operations managers.

**Purpose:** Monitor exception volume, status, priority, department, ageing and resolution activity.

| Visual / KPI in report | What it communicates | Business use |
|---|---|---|
| Total Exceptions | Count of exception records | Understand the recorded exception workload |
| Open Exceptions | Count of exceptions currently in open status | Monitor unresolved work |
| Resolved Exceptions | Count of exceptions in resolved status | Monitor completed resolution records |
| Resolution Rate | Resolved exceptions divided by total exceptions, under the measure's status definition | Monitor the share of recorded exceptions resolved |
| Exceptions by Department and Priority | Exception count grouped by assigned department and priority | Identify workload concentration and prioritize team attention |
| Unresolved Exception Ageing | Open exception counts grouped into ageing buckets | Identify older unresolved items |
| Exception Creation vs Resolution | Created and resolved exception trends over time | Compare incoming exception workload with resolution activity |
| Exception Status Distribution | Distribution of exception records by status | Understand the exception lifecycle mix |
| Exception Detail & Resolution Status | Exception ID, invoice number, vendor, priority, department, status and relevant dates | Investigate individual exceptions and follow-up status |
| Created Date, Priority, Department and Exception Status slicers | Filter exception analysis | Narrow the workload to a team, date range, priority or status |

**Decisions supported:**
- Which department has the largest exception workload?
- Which high-priority exceptions require follow-up?
- Are unresolved exceptions accumulating?
- Which ageing buckets contain older open items?
- Are exceptions being resolved at a pace that keeps up with new exception creation?
- Which invoice/vendor cases should be escalated or investigated?

**Ageing definition:** Ageing is the elapsed time between the exception creation date and the relevant reporting date for unresolved exceptions. The report uses an `Ageing Bucket` table. The exact bucket boundaries should be checked in the model's `Ageing Bucket.tmdl` definition before documenting specific day ranges.

**Due-date caution:** A due date is only meaningful when populated under a documented SLA. A blank due date must not be interpreted as overdue. Ageing and overdue status are different concepts.

### 7.4 Vendor & Procurement Analysis

**Audience:** Procurement managers, vendor-management teams, stores/receiving teams, AP analysts and finance management.

**Purpose:** Provide visibility into vendor status, vendor-related validation outcomes, purchase-order status and goods-receipt quantities.

| Visual / KPI in report | What it communicates | Business use |
|---|---|---|
| Total Vendors | Distinct vendor count | Understand the vendor-master population |
| Active Vendors | Vendor count with active status | Monitor the active supplier base |
| Current Invoice Value by Vendor | Currency-safe current invoice value grouped by vendor | Review current invoice value concentration by supplier |
| Vendor Validation Performance | Passed and failed checks by vendor | Compare validation outcomes across suppliers |
| Purchase Orders | Distinct PO count | Understand procurement order volume |
| Ordered Quantity | Sum of ordered quantity from the PO register | Monitor quantity commitments |
| Ordered vs Received Quantity by PO | PO ordered quantity compared with GRN received quantity | Identify incomplete receipts and PO-level quantity gaps |
| Goods Receipt Status | GRN count by receipt status | Monitor receipt-record status |
| Purchase Orders by Status | PO count by PO status | Review the approved and other PO status mix |
| Vendor Status Distribution | Vendor count by status | Monitor the composition of the vendor master |
| PO Date, Vendor Status, Vendor and PO Status slicers | Filter procurement and vendor analysis | Focus review on selected vendors, PO dates or statuses |

**Decisions supported:**
- Which vendors are associated with more failed validation checks?
- Which vendors are active or inactive?
- Which POs have a difference between ordered and received quantities?
- Which POs require receipt follow-up?
- How is current invoice value distributed across vendors, where currency is safe to aggregate?
- Are procurement records sufficiently complete to support invoice validation?

---

## 8. KPI and terminology dictionary

This section explains the business terminology used in the process and the measures represented in the report.

### 8.1 Invoice and financial terminology

| Term | Meaning in business | Calculation / interpretation |
|---|---|---|
| Invoice | Supplier's request for payment for goods or services | A document/transaction recorded with an invoice identifier and supplier details |
| Original invoice | First submitted invoice record in a correction chain | Count rows classified as `Original` |
| Corrected invoice | A later invoice record submitted to correct an earlier version | Count rows classified as `Corrected` |
| Invoice chain | Original invoice and its linked corrected/superseding records | Group records by `invoice_chain_id` |
| Latest record in chain | Most recent/current record representing the business invoice | Use records where `is_latest_in_chain = TRUE()` |
| Total Business Invoices | Current business invoices, not all document versions | Distinct count of nonblank `invoice_chain_id` among latest records |
| Invoice Records Processed | Number of invoice rows stored, including original and corrected records | `COUNTROWS(invoice_register)` |
| Current Invoice Value | Value from the latest record in each invoice chain | Sum `invoice_total` where `is_latest_in_chain = TRUE()` |
| Processed-Record Value | Sum of values across every invoice record, including originals and corrections | Sum `invoice_total` across all rows; not equivalent to current invoice value |
| Taxable Amount | Invoice value before GST | Sum of `taxable_amount` at the chosen record grain |
| GST Amount | Goods and Services Tax amount shown/calculated for the invoice | Sum of `gst_amount` at the chosen record grain |
| Invoice Total | Total amount claimed on the invoice | Usually taxable amount plus applicable tax and adjustments as represented by the source data |
| Average Invoice Value | Average current invoice value per current business invoice with an amount | Current invoice value divided by count of latest-chain records with nonblank invoice total |
| Currency-safe value | A financial total shown only when currency is sufficiently known and consistent | In this model, INR current value is returned only when exactly one reporting currency exists, it is INR, and no amount-bearing latest invoice has unknown currency |

### 8.2 Validation terminology and formulas

| Term | Meaning | Calculation |
|---|---|---|
| Total Validation Checks | Number of individual validation-result records | Count rows in `invoice_validation_results` under current filters |
| Passed Validation Checks | Number of checks with passed status | Count validation-result rows where status is passed |
| Failed Validation Checks | Number of checks with failed status | Count validation-result rows where status is failed |
| Validation Pass Rate | Share of performed checks that passed | `Passed Validation Checks / Total Validation Checks` |
| Invoice Validation Rate (Latest Record) | Share of current business invoices whose latest record is validated | `Validated Invoices (Latest Record) / Total Invoices` |
| Invoice Record Validation Rate | Share of all invoice records with validated status | `Validated Invoice Records / Invoice Records Processed` |
| Invoice Record Exception Rate | Share of all invoice records with `EXCEPTION_OPEN` status | `Invoice Records with Open Exception Status / Invoice Records Processed` |
| Expected value | Reference or calculated value expected by a validation rule | Value derived from PO/vendor/GRN/tax rule, as applicable |
| Actual value | Value extracted or recorded from the invoice | Value being tested by the rule |
| Failure reason | Explanation stored for a failed validation result | Recorded reason associated with the failed rule |
| False positive | A valid invoice/check incorrectly flagged as a failure | `Incorrectly failed valid cases / all valid cases tested` |
| False negative | An invalid invoice/check incorrectly allowed to pass | `Incorrectly passed invalid cases / all invalid cases tested` |
| Rule coverage | Share of required business controls implemented and tested | `Implemented and tested applicable rules / total required rules` |

**Do not mix the grains:** A validation-check count is not an invoice count. An invoice can have many validation-result rows. Likewise, a corrected invoice is a new invoice record but may still belong to the same business invoice chain.

### 8.3 Exception management terminology and formulas

| Term | Meaning | Calculation / interpretation |
|---|---|---|
| Exception | A recorded condition requiring investigation, correction, approval or another action | Created when a configured validation/control condition requires follow-up |
| Total Exceptions | Count of exception records | Count rows in `invoice_exceptions` |
| Open Exceptions | Exceptions whose status is open under the measure's status logic | Count exception records in open status |
| Resolved Exceptions | Exceptions whose status is resolved | Count exception records in resolved status |
| Exception Resolution Rate | Share of exception records resolved | `Resolved Exceptions / Total Exceptions` |
| Exception Priority | Business priority assigned to an exception | Categorical value such as High or other configured levels; not a monetary calculation |
| Assigned Department | Department responsible for follow-up | Category stored on the exception record |
| Exception Age | Time an unresolved exception has remained open | `Reporting date/time - created date/time` |
| Ageing bucket | Grouping of exception age into defined ranges | Assign exception age to the ranges configured in the `Ageing Bucket` table |
| Exception Creation Trend | Number of exceptions created over time | Count exceptions using created-date relationship |
| Exception Resolution Trend | Number of exceptions resolved over time | Count resolved exceptions using resolved-date relationship |
| Resolution response | A response/action recorded in the resolution log | Count rows in `exception_resolution_log`; this is response activity, not necessarily closure |
| Average resolution time | Average elapsed time for resolved exceptions | `Sum(resolved timestamp - created timestamp) / number of resolved exceptions` |
| SLA | Service-level agreement defining an expected response/resolution time | Compare elapsed time or due date against a documented SLA; do not infer an SLA from blank due dates |

### 8.4 Procurement and vendor terminology

| Term | Meaning | Calculation / interpretation |
|---|---|---|
| Vendor master | Controlled list of supplier identities and attributes | Stored in `vendor_master` |
| Active vendor | Vendor whose status is active | Count vendors filtered to active status |
| Total Vendors | Distinct vendors in the master | Distinct count of `vendor_id` |
| Purchase Order (PO) | Authorized procurement document describing what is ordered and commercial terms | Identified by `po_number` |
| Approved PO | Purchase order with approved status | Count POs where `po_status = "Approved"` |
| Goods Receipt Note (GRN) | Record of goods received by the company | Stored in `grn_register` |
| Ordered quantity | Quantity committed on a PO | Sum `po_register[ordered_qty]` |
| Received quantity | Quantity recorded as received in GRN records | Sum `grn_register[received_qty]` |
| Goods receipt quantity difference | Gap between ordered and received quantities | `Total Ordered Quantity - Total Received Quantity`; in the model, a missing GRN is treated as zero received for this difference |
| PO with no GRN | Purchase order without a matching GRN record | Count POs for which no related GRN row exists |
| Incomplete goods receipt | PO where total received quantity is below ordered quantity | Count POs where ordered quantity > received quantity (missing receipt treated as zero) |
| Partially received PO | PO with some goods received, but less than ordered | Count POs where `0 < received quantity < ordered quantity` |
| GSTIN | Goods and Services Tax Identification Number | Compare invoice GSTIN with vendor master GSTIN |
| Vendor validation performance | Passed and failed validation checks associated with vendors | Group validation-result counts by vendor |

### 8.5 Data, automation and analytics terminology

| Term | Meaning in this project |
|---|---|
| Workflow orchestration | Coordinating triggers, processing steps, decisions and integrations in n8n |
| Trigger | Event that starts a workflow, such as an incoming Gmail message |
| Structured extraction | Converting unstructured document content into named fields and values |
| Large Language Model (LLM) | Model used here to assist with interpreting invoice document content and extracting fields |
| Deterministic validation | Rule-based checks that produce repeatable outcomes from the same input and reference data |
| Human-in-the-loop (HITL) | A process in which an employee reviews, decides or supplies information when automation cannot or should not make the final decision |
| Relational database | Database organizing information into related tables |
| Primary key | Column or key identifying a row uniquely within a table |
| Foreign key | Column linking a row to a related record in another table |
| Referential integrity | Database principle that relationships should point to valid related records |
| SQL JOIN | Operation that combines related rows from tables using matching keys |
| Audit trail | Historical record of processing, decisions, changes and actions |
| Semantic model | Power BI layer containing tables, relationships, measures and metadata used by reports |
| Data model relationship | Defined link between tables that allows filters and related values to propagate |
| Power Query | Power BI data preparation and transformation layer |
| DAX | Data Analysis Expressions, the formula language used for Power BI calculated measures and other model calculations |
| Filter context | The set of filters applied to a DAX measure by slicers, visuals, page/report filters and relationships |
| Active relationship | Relationship Power BI uses by default for filter propagation |
| Inactive relationship | Relationship available to a measure when explicitly activated, for example with `USERELATIONSHIP` |
| Data grain | What one row represents, such as one invoice record, one business invoice chain, one validation check or one exception |
| Data quality | Fitness of data for use, including completeness, validity, consistency, uniqueness and accuracy |
| Currency normalization | Identifying the currency associated with amounts so that unlike currencies are not added without conversion |
| Ageing analysis | Categorizing unresolved work by elapsed time |
| Drill/filter analysis | Narrowing a visual or report to investigate a particular vendor, date, status, department or rule |

---

## 9. DAX measure logic: key calculations used by the report

The supplied semantic model contains a dedicated `_Measures` table. The following formulas explain the main business calculations represented in the report. Names are kept aligned with the model where possible.

> The formulas below are readable business definitions. For exact implementation, use the corresponding measure in `invoce validation.SemanticModel/definition/tables/_Measures.tmdl`.

| Measure in model | Business calculation | Important interpretation |
|---|---|---|
| `Invoice Records Processed` | `COUNTROWS(invoice_register)` | Counts document records, not distinct business invoice chains |
| `Original Invoice Records` | Invoice record count filtered to `invoice_record_type = "Original"` | Counts original document records |
| `Corrected Invoice Records` | Invoice record count filtered to `invoice_record_type = "Corrected"` | Counts corrected document records |
| `Validated Invoice Records` | Invoice record count filtered to `invoice_status = "VALIDATED"` | Record-level validated count |
| `Invoice Records with Open Exception Status` | Invoice record count filtered to `invoice_status = "EXCEPTION_OPEN"` | Record-level invoice status count, not the exception table count |
| `Invoice Record Validation Rate` | Validated invoice records / invoice records processed | Record-grain rate |
| `Invoice Record Exception Rate` | Invoice records with open exception status / invoice records processed | Record-grain rate |
| `Total Invoices` | Distinct count of nonblank `invoice_chain_id` for latest records | Current business invoice count |
| `Current Invoice Value (Latest Record)` | Sum of `invoice_total` for latest records | Avoids adding superseded original and corrected versions together |
| `Current Taxable Amount (Latest Record)` | Sum of `taxable_amount` for latest records | Current taxable value at chain grain |
| `Current GST Amount (Latest Record)` | Sum of `gst_amount` for latest records | Current GST value at chain grain |
| `Average Value per Invoice (Latest Record)` | Current invoice value / latest-chain records with a nonblank invoice total | Average current business invoice value |
| `Validated Invoices (Latest Record)` | Latest invoice records with `VALIDATED` status | Current invoice-level validated count |
| `Invoices with Open Exception Status (Latest Record)` | Latest invoice records with `EXCEPTION_OPEN` status | Current invoice-level open-exception status count |
| `Invoice Validation Rate (Latest Record)` | Validated latest-record invoices / total business invoices | Invoice-grain validation rate |
| `Total Validation Checks` | Count of validation-result records | Check-grain denominator |
| `Passed Validation Checks` | Count of validation-result records with passed status | Check-grain numerator component |
| `Failed Validation Checks` | Count of validation-result records with failed status | Failed check count |
| `Validation Pass Rate` | Passed checks / total checks | Check-grain pass rate |
| `Open Exceptions` | Count of exception records filtered to open status | Exception-grain workload measure |
| `Resolved Exceptions` | Count of exception records filtered to resolved status | Exception-grain completed count |
| `Total Exceptions` | Count of exception records | Exception-grain total |
| `Exception Resolution Rate` | Resolved exceptions / total exceptions | Resolution share under current filters |
| `Exceptions Created` | Exception count evaluated using created-date role | Creation trend |
| `Exceptions Resolved (by Resolved Date)` | Exception count evaluated using resolved-date role | Resolution trend |
| `Unresolved Exceptions by Age` | Count of unresolved exceptions grouped by configured ageing bucket | Age profile of unresolved workload |
| `Total Vendors` | Distinct count of vendor IDs | Vendor-master population |
| `Active Vendors` | Vendor count filtered to active status | Active supplier population |
| `Total Purchase Orders` | Distinct count of PO numbers | Procurement order count |
| `Approved Purchase Orders` | PO count filtered to approved status | Approved PO count |
| `Total Ordered Quantity` | Sum of PO ordered quantity | Quantity commitment |
| `Total Received Quantity` | Sum of GRN received quantity | Recorded receipt quantity |
| `Goods Receipt Quantity Difference` | Ordered quantity minus received quantity, with no GRN treated as zero received | Quantity gap; investigate before treating it as a shortage |
| `GRN Count` | Count of GRN rows | Receipt-record count |
| `Purchase Orders with No GRN` | Count of POs with no related GRN row | Missing receipt record indicator |
| `Purchase Orders with Incomplete Goods Receipt` | Count of POs where received quantity is below ordered quantity | Includes POs with no GRN |
| `Purchase Orders Partially Received` | Count of POs with some receipt but received quantity below ordered quantity | Partial-receipt indicator |
| `Total Resolution Responses` | Count of resolution-log rows | Response activity; not equivalent to resolved exception count |
| `Current Invoice Value (Currency Safe)` | Returns the current value only when the current records have one known reporting currency, that currency is INR, and no amount-bearing latest invoice has unknown currency | Prevents an unsupported INR total |

### Why the model distinguishes record grain and invoice-chain grain

A corrected invoice is a new document record. It should remain visible for traceability, but it should not automatically be counted as an additional business invoice or added to the original invoice value.

The model therefore distinguishes:

- **Record grain:** Every original and corrected invoice row.
- **Chain grain:** One current business invoice represented by the latest record in a valid correction chain.

For management invoice counts and current invoice value, chain-grain measures are generally the appropriate measures. Record-grain measures remain useful for understanding processing activity and correction volume.

### Currency-quality control

The model includes reporting-currency quality logic. The current INR KPI is suppressed when:
- More than one reporting currency is present.
- An amount-bearing latest invoice has unknown currency.
- No known currency is available.
- The known currency is not INR.

This is an intentional data-quality safeguard. The model does not silently assume that a blank invoice currency is INR merely because a related PO may be denominated in INR.

### Date-role handling

The semantic model includes a Date table and multiple date relationships. Invoice date is the active invoice-date relationship. Other dates, such as invoice received date, validation checked date, exception created date, exception due date, exception resolved date and resolution response date, are represented by inactive relationships where required.

Measures can activate the appropriate date role using `USERELATIONSHIP`. This prevents a chart intended to show resolution activity from accidentally being evaluated using invoice date.

---

## 10. Data model and source tables

The supplied Power BI semantic model imports the following operational tables and adds two analytical helper tables plus a measures table.

| Table | Role in the model |
|---|---|
| `invoice_register` | Invoice records, invoice chain attributes, amounts, status, dates, vendor and PO references |
| `vendor_master` | Vendor identity, name, GSTIN, city, status and email |
| `po_register` | PO number, vendor, date, status, ordered quantity, unit price, item and currency |
| `grn_register` | PO-linked receipt information and received quantity |
| `invoice_validation_results` | Individual validation outcomes, check names, statuses, expected/actual values and failure reasons |
| `validation_rule_master` | Rule codes, names, categories, assigned departments, default priorities and descriptions |
| `invoice_exceptions` | Exception ID, invoice link, priority, department, status and lifecycle dates |
| `exception_resolution_log` | Resolution responses and response dates |
| `Date` | Calendar dimension used for date analysis |
| `Ageing Bucket` | Buckets used to group unresolved exception age |
| `_Measures` | Central location for DAX measures |

### Important model relationships

The model includes relationships such as:

- `invoice_register[vendor_id]` → `vendor_master[vendor_id]`
- `po_register[vendor_id]` → `vendor_master[vendor_id]`
- `invoice_validation_results[invoice_id]` → `invoice_register[invoice_id]`
- `invoice_exceptions[invoice_id]` → `invoice_register[invoice_id]`
- `exception_resolution_log[exception_id]` → `invoice_exceptions[exception_id]`
- `grn_register[po_number]` → `po_register[po_number]`
- `invoice_validation_results[rule_code]` → `validation_rule_master[rule_code]`
- `invoice_register[invoice_date]` → `Date[Date]` (active date relationship)

The model also contains inactive relationships for alternative date roles and the invoice-to-PO relationship. Measures activate those relationships when needed.

**Data-model caution:** Relationship correctness and table grain matter. A one-to-many relationship should be based on a unique key on the one-side. Joining tables with multiple rows on both sides can multiply quantities or monetary amounts. The model's procurement measures deliberately calculate PO ordered quantities from `po_register` and received quantities from `grn_register` rather than summing a joined rowset that could duplicate PO quantities.

---

## 11. What the project achieved

### 11.1 Implemented capabilities

The project implementation brought the following capabilities together:

1. **Centralized reference data:** Vendor, PO and GRN records are available in PostgreSQL for validation lookups.
2. **Automated invoice intake:** Gmail-based invoice intake is connected to the document-processing workflow.
3. **AI-assisted extraction:** A locally hosted Qwen model through Ollama assists in converting invoice PDF content into structured fields.
4. **Rule-based validation:** Invoice fields are checked against vendor and procurement reference data and configured validation rules.
5. **Explainable failures:** Validation outcomes are stored at check level, including status and failure reason.
6. **Exception management:** Failed controls can generate structured exception records with priority, department and status information.
7. **Human-led resolution:** Employees can submit decisions, comments and supporting information through the resolution process.
8. **Corrected invoice revalidation:** A corrected invoice can be submitted and reprocessed while retaining correction-chain and resolution traceability.
9. **Centralized operational data:** PostgreSQL stores the operational records used by the workflow and reporting layer.
10. **Management reporting:** Power BI provides four report pages covering executive overview, invoice validation, exception/risk analysis and vendor/procurement analysis.
11. **Data-quality safeguards:** The semantic model distinguishes document records from current invoice chains, handles missing invoice dates in trends and prevents unsupported INR totals when currency information is unknown or mixed.

### 11.2 Controlled test evidence

The following test results were documented during project development.

#### Test A — Standard invoice validation

| Attribute | Test result |
|---|---|
| Vendor | Apex |
| PO | PO-1001 |
| Invoice | INV-9001 |
| Invoice record ID | 1 |
| Expected invoice status | `VALIDATED` |
| Validation checks passed | 13 of 13 |
| Outcome | Invoice reached `VALIDATED` status |

The test demonstrates that the configured checks can pass when the supplied test invoice data is consistent with the reference records and validation logic.

#### Test B — Inactive vendor detection

| Attribute | Test result |
|---|---|
| Vendor | Delta Packaging Solutions |
| Vendor ID | V004 |
| PO | PO-1004 |
| Invoice | INV-TEST-V004-003 |
| Invoice record ID | 6 |
| Vendor status | Inactive |
| Validation checks passed | 12 of 13 |
| Failed rule | `VENDOR_INACTIVE` |
| Exception ID | 6 |
| Exception priority | HIGH |
| Exception status | OPEN |

The test demonstrates that the system identified the inactive-vendor condition and recorded an exception while the other tested controls passed.

#### Test C — Corrected invoice and revalidation

| Attribute | Test result |
|---|---|
| Original scenario | GSTIN mismatch |
| Corrected invoice | INV-9001-R1 |
| Corrected invoice record ID | 4 |
| Validation checks passed | 13 of 13 |
| Corrected invoice status | `VALIDATED` |
| Associated resolution outcome | Exception marked `RESOLVED` |

The test demonstrates that the correction workflow can receive a corrected document, re-run validation and record a resolved exception outcome.

**Test-evidence limitation:** These are controlled test cases using the project dataset. They demonstrate that the configured paths worked for those scenarios. They do not establish production accuracy across all invoice layouts, vendors, tax cases or transaction volumes.

### 11.3 Achievement summary

| Achievement | Evidence available | Business significance |
|---|---|---|
| Four connected n8n workflows | Workflow implementation and test history discussed during development | Separates reference-data loading, invoice intake, validation/exception creation and resolution responsibilities |
| 13-check validation scenario | Standard invoice test passed 13/13 checks | Demonstrates successful execution of the configured checks for a valid test case |
| Inactive vendor control | Inactive-vendor test failed the `VENDOR_INACTIVE` rule and created a HIGH open exception | Demonstrates detection and escalation of a vendor compliance issue |
| Corrected invoice process | Corrected invoice passed 13/13 checks and related exception was resolved | Demonstrates controlled correction and revalidation |
| Relational operational data | PostgreSQL schema and Power BI model tables | Supports traceability across invoices, vendors, POs, GRNs, checks and exceptions |
| Four-page management report | Supplied PBIP report definition | Provides separate views for executive monitoring, validation, exception management and procurement/vendor analysis |
| Currency-safe executive KPI | DAX measure `Current Invoice Value (Currency Safe)` | Avoids presenting an unsupported INR total when currency quality is uncertain |
| Invoice-chain logic | Latest-record and chain-grain DAX measures | Prevents corrected document versions from being double-counted as separate current business invoices |

---

## 12. How achievement and business impact should be measured

The current test results establish functional behaviour. To quantify operational improvement after a real deployment, the company would need baseline measurements and post-implementation measurements over comparable periods.

### 12.1 Process efficiency

**Average invoice processing time**

`Average processing time = Total elapsed processing time / Number of invoices processed`

Measure from the agreed start event (for example, invoice receipt) to the agreed end event (for example, validation completion or AP review completion). Use the same definition before and after implementation.

**Time saved**

`Time saved = Baseline average processing time - Post-implementation average processing time`

For total hours saved:

`Total hours saved = (Baseline minutes per invoice - New minutes per invoice) × Invoice volume / 60`

Illustrative example only:

- Baseline manual processing: 15 minutes per invoice.
- Post-automation employee handling: 5 minutes per invoice.
- Monthly invoice volume: 200.

`(15 - 5) × 200 / 60 = 33.3 hours`

This is a hypothetical calculation, not a measured result from the supplied project.

### 12.2 Validation and control effectiveness

**Validation pass rate**

`Passed validation checks / Total validation checks × 100`

Shows the share of individual checks that passed. It is a check-level metric, not an invoice-level success rate.

**Invoice validation rate**

`Validated current business invoices / Total current business invoices × 100`

Shows the share of current invoice chains whose latest record is validated.

**First-pass yield**

`Invoices validated without correction or resubmission / Eligible invoices processed × 100`

This requires a reliable way to identify whether an invoice needed correction. It should not be substituted with the general validation pass rate.

**Duplicate detection rate**

`Known duplicate cases correctly detected / Known duplicate cases tested × 100`

A test set containing known duplicate and non-duplicate cases is required.

**False-positive rate**

`Valid cases incorrectly flagged / All valid cases tested × 100`

**False-negative rate**

`Invalid cases incorrectly passed / All invalid cases tested × 100`

A production control should monitor both types of error, not only the number of failed checks.

### 12.3 Exception management

**Exception resolution rate**

`Resolved exception records / Total exception records × 100`

**Average exception resolution time**

`Total elapsed time from exception creation to resolution / Number of resolved exceptions`

**Backlog movement**

`Opening unresolved exceptions + New exceptions - Exceptions resolved = Closing unresolved exceptions`

This helps management determine whether the team is reducing or accumulating unresolved work.

**Ageing distribution**

Count unresolved exceptions in each configured age bucket. This helps prioritize old items, but an ageing bucket does not itself prove that an SLA has been breached.

### 12.4 Financial control indicators

**Flagged discrepancy value**

`Sum of monetary differences recorded for invoices requiring investigation`

Use a consistent currency and a defined discrepancy calculation. Do not add unlike currencies without an approved conversion method.

**Potential duplicate exposure**

`Sum of values associated with confirmed duplicate submissions requiring review`

This is an investigation measure. It becomes a prevented-payment figure only when evidence shows that a duplicate payment would otherwise have occurred and was actually stopped.

**Confirmed avoided loss**

This should only be reported when the company can evidence:
- The original payment risk.
- The amount at risk.
- The intervention made.
- The payment outcome.
- The absence of double counting.

### 12.5 How to compare baseline and post-implementation performance

| Measure | Before implementation | After implementation | Required evidence |
|---|---|---|---|
| Average invoice processing time | Measure from manual process | Measure from automated process | Timestamped invoice lifecycle records |
| Manual effort per invoice | Time study or staff log | Time study or workflow/user activity log | Comparable work-sampling method |
| First-pass yield | Historical invoice outcomes | Post-deployment invoice outcomes | Original/corrected invoice linkage |
| Duplicate detection | Historical known duplicate cases | Detected duplicate cases | Confirmed duplicate test/incident register |
| Exception resolution time | Historical exception records | New exception records | Created and resolved timestamps |
| Open exception backlog | Opening/closing historical counts | Opening/closing post-deployment counts | Consistent status definitions |
| Financial discrepancy exposure | Historical flagged discrepancy values | New flagged discrepancy values | Invoice amounts, currency and discrepancy evidence |

### 12.6 How the measurements help the team

| Finding from measurement | Team response |
|---|---|
| Processing time remains high | Review document extraction failures, manual review steps and workflow bottlenecks |
| First-pass yield is low | Investigate recurring supplier errors, PO quality and invoice submission requirements |
| A validation rule has frequent failures | Check whether the issue is supplier behaviour, reference-data quality or rule configuration |
| A vendor has repeated GSTIN or identity mismatches | Coordinate vendor-master verification and supplier correction |
| Open exceptions are increasing | Reallocate work, investigate bottlenecks and escalate unresolved high-priority cases |
| Older exceptions are accumulating | Review ownership, missing documents and agreed resolution timelines |
| Ordered and received quantities differ | Ask procurement/stores to verify delivery and GRN records |
| Currency quality is incomplete | Correct source currency information before publishing a financial total |

**Business impact statement:** The solution creates the capability to reduce repetitive invoice checking, improve consistency of procurement controls, make exceptions traceable and provide teams with a shared operational view. Actual time savings, loss prevention and productivity improvement must be calculated from production baseline and post-deployment evidence.

---

## 13. Data quality, assumptions and limitations

Reliable reporting depends on the quality and meaning of the source data. The following points should be considered before treating the report as a production control dashboard.

### 13.1 Currency completeness

During project review, invoice currency was found to be blank in the test data while PO currency contained INR. The model does not automatically copy INR into blank invoice currency fields. Instead, it uses reporting-currency quality logic and suppresses the INR current-value KPI if an amount-bearing latest invoice has unknown currency or the records contain mixed currencies.

**Action:** Populate invoice currency from an authoritative source or approved business rule before using the financial total operationally.

### 13.2 Missing invoice dates

A test invoice had a blank invoice date. The model includes date-quality measures and dated-only measures for invoice-date trends. An invoice without a valid invoice date should not silently be assigned an invented date.

**Action:** Correct the source invoice date or retain the record outside invoice-date trend calculations until verified.

### 13.3 Exception due dates and ownership

Some exception records had blank due dates and assigned-to values during data review.

**Action:** Define an exception ownership process and an approved SLA. Populate owner and due date from the operational process. Do not label an exception overdue without a valid due date and a defined SLA.

### 13.4 Vendor display and relationships

Vendor names in Power BI depend on a valid relationship between invoice/vendor identifiers and `vendor_master`. A missing or unmatched `vendor_id` can result in blank vendor descriptions.

**Action:** Validate key completeness, uniqueness of vendor IDs and referential integrity. Do not infer a vendor name from an unrelated field.

### 13.5 Correction-chain integrity

Current invoice measures depend on `invoice_chain_id` and `is_latest_in_chain`.

**Action:** Ensure every corrected record has a valid parent/chain relationship, that only the intended current record is flagged as latest, and that invalid or circular chains are surfaced as data-quality issues.

### 13.6 Timestamp and time-zone consistency

Timestamps without an explicit time-zone convention can create ambiguity when comparing processing and resolution times.

**Action:** Define the system time-zone standard and apply it consistently across workflow timestamps and Power BI reporting.

### 13.7 Operational versus test data

The current dataset includes controlled test scenarios. Small test volumes are useful for validating logic but are not representative of normal business seasonality, vendor diversity or production error rates.

**Action:** Re-test with a larger, representative and approved dataset before claiming operational accuracy or business savings.

---

## 14. Recommended future enhancements

The following are potential enhancements, not claims about functionality already completed:

- Production-grade OCR and document-layout handling for scanned PDFs.
- Confidence scoring and manual review for low-confidence extracted fields.
- Configurable price, quantity and tax tolerances approved by Finance/Procurement.
- Role-based access for AP, Procurement and approvers.
- SLA-driven assignment, reminders and escalation.
- Payment-system integration after formal approval controls.
- Automated reconciliation against bank/payment records.
- More comprehensive duplicate matching across normalized vendor, invoice number, date and amount.
- Monitoring for workflow failures, retries and document-processing exceptions.
- Production refresh orchestration and controlled access to the Power BI report.
- Baseline/post-deployment measurement of processing time, manual effort and exception outcomes.

---

## 15. Project demonstration guide

A concise demonstration can follow this order:

1. Show a supplier invoice arriving in Gmail.
2. Show the n8n intake workflow and the extracted structured fields.
3. Show the relevant vendor, PO and GRN records in PostgreSQL.
4. Run or display a valid invoice test and its validation results.
5. Show the inactive-vendor case and the generated exception.
6. Open the exception-resolution form and explain the employee decision/corrected-document path.
7. Show the corrected invoice and its revalidation result.
8. Open the Power BI Executive Overview.
9. Move to Invoice Validation and explain check-level pass/fail analysis.
10. Move to Exception & Risk Analysis and explain status, priority and ageing.
11. Move to Vendor & Procurement Analysis and explain vendor checks, PO status and ordered-versus-received quantity.
12. Finish by explaining which business decisions each team can make and which operational benefits still require production measurement.

---

## 16. Repository / evidence structure

Use the following structure when adding the workflow exports and supporting evidence.

```text
invoice-validation-project/
│
├── README.md
│
├── n8n-workflows/
│   ├── reference-data-import.json
│   ├── gmail-invoice-intake.json
│   ├── invoice-exception-management.json
│   └── exception-resolution.json
│
├── workflow-screenshots/
│   ├── reference-data-import.png
│   ├── gmail-invoice-intake.png
│   ├── invoice-exception-management.png
│   └── exception-resolution.png
│
├── power-bi/
│   └── invoce validation/
│       ├── invoce validation.pbip
│       ├── invoce validation.Report/
│       └── invoce validation.SemanticModel/
│
├── database/
│   ├── schema.sql
│   ├── reference-data/
│   └── test-data/
│
└── evidence/
    ├── valid-invoice-test.png
    ├── inactive-vendor-exception.png
    └── corrected-invoice-revalidation.png
```

Only include files that are actually available and safe to share. Remove credentials, access tokens, private email addresses, supplier-sensitive information and production data before publishing.

---

## 17. Final project outcome

This project demonstrates an integrated approach to invoice operations analytics:

- Supplier invoice information is captured from an email-based intake process.
- AI assists with extracting structured information from invoice documents.
- PostgreSQL provides the central operational data layer.
- Rule-based validation checks invoice information against vendor and procurement records.
- Exceptions are recorded with reasons and can be reviewed through a human-led resolution process.
- Corrected invoices can be revalidated while retaining traceability.
- Power BI provides management views across invoice processing, validation controls, exception risk and vendor/procurement performance.

The key achievement is the implementation and controlled testing of an end-to-end invoice validation and exception-management process, supported by a Power BI semantic model and four management report pages.

**The business value is the improved ability to process invoices consistently, identify discrepancies before further payment processing, trace corrective actions and make operational decisions using centralized information. Quantified production savings or prevented losses should be claimed only after they are measured and evidenced.**

---

## Appendix A — Separate problem statement document

A separate, standalone **Problem Statement** document is intentionally not included in this README. It can be created as a separate deliverable covering:
- Business background and operating context.
- AS-IS process and pain points.
- Root causes and business risks.
- TO-BE objectives and scope.
- Stakeholders and success criteria.

This keeps the README focused on the complete solution, implementation, terminology, report interpretation, achievement evidence and measurement methodology.
"""

out = Path("/mnt/data/README_Invoice_Validation_Automation.md")
out.write_text(readme, encoding="utf-8")
print(f"Created: {out}\nSize: {out.stat().st_size:,} bytes\nLines: {len(readme.splitlines()):,}")
