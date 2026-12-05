# 09 — Guide My Prep FEES & BILLING LEDGER SYSTEM SPECIFICATION

---

## 1. Financial Ledger Architecture

The **Guide My Prep Billing System** tracks institutional tuition fees, laboratory charges, scholarship concessions, and payment vouchers. It provides transparent financial ledgers for both administrators and parents.

```mermaid
graph LR
    FeeAssigned[1. Term Fee Scheduled] --> DueTrigger[2. Due Date Alert]
    DueTrigger --> PaymentReceived[3. Payment Received via UPI / Cash]
    PaymentReceived --> ReceiptGen[4. Auto-Generated Receipt RCP-YYYY-XXXX]
    ReceiptGen --> LedgerSync[5. Balance Updated in Student Ledger]
    LedgerSync --> ParentPortal[6. 1-Click Printable Voucher in Portal]
```

---

## 2. Payment Transaction Schema & Receipt Numbering

Each financial transaction is recorded immutably in MongoDB (`server/models/Fee.js`):

```javascript
const feeSchema = new mongoose.Schema({
  receiptNumber: { type: String, unique: true }, // Format: RCP-YYYY-XXXX
  student: { type: mongoose.Schema.Types.ObjectId, ref: 'Student', required: true },
  amount: { type: Number, required: true },
  month: { type: String, required: true },
  paymentDate: { type: Date, default: Date.now },
  paymentMode: { 
    type: String, 
    enum: ['upi', 'cash', 'bank_transfer', 'cheque', 'card'], 
    default: 'upi' 
  },
  transactionReference: { type: String }, // Bank UTR or UPI Reference
  status: { type: String, enum: ['paid', 'pending', 'overdue'], default: 'paid' },
  concessionAmount: { type: Number, default: 0 },
  concessionReason: { type: String },
  remarks: { type: String },
  collectedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }
}, { timestamps: true });
```

### Atomic Receipt Generator
Receipt numbers follow the strict standard `RCP-YYYY-XXXX` (e.g., `RCP-2026-0042`). They are generated sequentially via atomic database counters, guaranteeing continuous audit sequences.

---

## 3. Defaulter Tracking & Aging Analysis

The Admin Console (`next-client/components/admin/FeesTab.tsx`) highlights outstanding balances and overdue tuition:

| Aging Bucket | Operational Risk Level | Counselor Action |
|---|---|---|
| **Current (0–15 Days)** | Normal | Standard tuition reminder notification sent via portal. |
| **Overdue (16–30 Days)** | Moderate | Automated WhatsApp/SMS reminder to parent with payment link. |
| **Delinquent (31–60 Days)** | High | Counselor telephone follow-up; scheduled parent meeting. |
| **Critical Defaulter (60+ Days)** | Severe | Escalated to Center Manager; batch seat re-allocation review. |

---

## 4. Student & Parent Unified Ledger (`/portal/fees`)

Parents and students share complete visibility into their financial standing:
- **Real-Time Balance Display:** Displays Total Program Fee, Amount Paid to Date, and Outstanding Balance.
- **1-Click Printable Vouchers:** Download or print official A4 tax invoices and payment vouchers with institutional stamp, signature lines, and payment mode breakdowns.
- **Payment History Ledger:** Detailed itemized list of all past transactions with bank transaction references and payment dates.

