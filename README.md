# Inventory Decision Assistant

> AI-powered inventory monitoring system that detects stock anomalies and delivers actionable reorder or stop-order recommendations to managers via Telegram — with approval workflow and auto-logging.

---

## The Problem

Most operations teams already have inventory data — but no system that automatically detects when to reorder, which vendors to contact, and who needs to approve it. Everything is reactive and manual.

> *"Forecasts don't improve business performance. Decisions do."*

This project bridges that gap: from raw stock data to a decision-ready recommendation, waiting for human approval — not just another report.

---

## How It Works

```
Manager types "update" in Telegram
         ↓
n8n reads inventory data from Google Sheets
         ↓
AI (Groq/LLaMA) analyzes stock conditions
         ↓
System detects anomalies:
  ├── Stock < Minimum → REORDER alert + vendor recommendations
  └── Stock > Maximum → STOP ORDER alert
         ↓
Notification sent to manager via Telegram Bot
         ↓
Manager replies: APPROVE / REJECT / CONFIRM
         ↓
Result auto-logged to Google Sheets (PO Log)
         ↓
Confirmation message sent back to Telegram
```

---

## Demo

**Trigger via Telegram:**

```
Manager: update
```

**Bot Response (Reorder):**
```
⚠️ STOK RENDAH TERDETEKSI

Item         : Bahan A
Stok saat ini : 20 unit
Minimum stok  : 100 unit
Reorder qty   : 240 unit

Vendor yang bisa dihubungi:
1. PT Maju Jaya — Budi Santoso — 08123456789
2. CV Sentosa Abadi — Ani Rahayu — 08987654321
─────────────────────
Item         : Bahan C
Stok saat ini : 90 unit
Minimum stok  : 100 unit
Reorder qty   : 200 unit

Vendor yang bisa dihubungi:
1. UD Berkah Makmur — Doni Pratama — 08555123456
2. CV Karya Mandiri — Sari Dewi — 08771234567
─────────────────────

Ketik APPROVE untuk setujui semua atau REJECT untuk batalkan
```

**After APPROVE:**
```
✅ REORDER DISETUJUI

Permintaan reorder berikut telah dicatat di PO Log:
1. Bahan A — 240 unit
2. Bahan C — 200 unit

Tanggal: 2026-07-26
Approved by: Manager

Silakan hubungi vendor yang tertera.
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Automation Engine | n8n (cloud) |
| AI / LLM | Groq API — LLaMA 3.1 |
| Database & Input | Google Sheets |
| Notification & Approval | Telegram Bot API |

---

## Data Structure

### Sheet 1 — Inventory

| No | Item / Bahan | Stok Saat Ini | Minimum Stok | Maksimum Stok | Kategori | Status |
|---|---|---|---|---|---|---|
| 1 | Bahan A | 20 | 100 | 300 | Raw Material | Rendah |
| 2 | Bahan B | 350 | 80 | 300 | Raw Material | Overstock |

### Sheet 2 — Vendor Database

| No | Nama Vendor | Kategori Supply | Nama PIC | No. HP / WA | Email | Catatan |
|---|---|---|---|---|---|---|
| 1 | PT Maju Jaya | Raw Material | Budi Santoso | 08123456789 | budi@majujaya.com | Lead time 2 hari |

### Sheet 3 — Pending Orders

Temporary storage for reorder/overstock alerts awaiting approval.

### Sheet 4 — PO Log

Auto-populated after every APPROVE / REJECT / CONFIRM action.

| No | Tanggal | Item / Bahan | Tipe | Qty Reorder | Vendor | Status | Approved By |
|---|---|---|---|---|---|---|---|
| 1 | 2026-07-26 | Bahan A | Reorder | 240 | PT Maju Jaya | Approved | Manager |

---

## Workflow Architecture

```
[Telegram Trigger]
      ↓
[IF: "update"?] ──────────────────────────────────────────────┐
      │                                                         │
      └── FALSE → [IF: "APPROVE"?]                            ↓
                        ├── TRUE → [Baca Pending] → [PO Log] → [Telegram]
                        └── FALSE → [IF: "REJECT"?]
                                        ├── TRUE → [Baca Pending] → [PO Log] → [Telegram]
                                        └── FALSE → [IF: "CONFIRM"?]
                                                        ├── TRUE → [Baca Pending] → [PO Log] → [Telegram 📝]
                                                        └── FALSE → (ignored)

[IF: "update"?] TRUE:
[Baca Inventory] + [Baca Vendor]
      ↓
[Code: merge inventory + vendor by category]
      ↓
[IF1: Stok < Minimum?]
      ├── TRUE → [Aggregate] → [AI Analysis] → [Save Pending] → [Telegram]
      └── FALSE → [IF2: Stok > Maksimum?]
                      ├── TRUE → [Aggregate] → [Save Pending] → [Telegram]
                      └── FALSE → (no action)
```

---

## Key Features

- **Trigger on-demand** via Telegram chat command
- **AI-generated recommendations** with vendor matching by category
- **Dual anomaly detection**: low stock (reorder) and overstock (stop order)
- **Human-in-the-loop approval**: APPROVE / REJECT / CONFIRM
- **Auto-logging** to Google Sheets PO Log with sequential numbering
- **Pending Orders buffer**: prevents duplicate processing across sessions

---

## Business Impact

This system addresses a common gap in SME operations: data exists, but decisions are delayed because insights don't reach the right person at the right time with enough context to act.

By combining real-time stock monitoring, AI-powered vendor matching, and a chat-based approval flow, this project demonstrates how automation can be measured by its **decision impact**, not just its technical output.

---

## Project Status

| Phase | Status |
|---|---|
| Phase 1: Foundation & Setup | Complete |
| Phase 2: AI Integration | Complete |
| Phase 3: Approval Flow & Logging | Complete |
| Phase 4: Portfolio Polish | In Progress |

---

## Planned Improvements (V2)

- Multi-user approval with role-based access
- Auto-generate Purchase Order PDF after APPROVE
- WhatsApp Business API integration
- Real-time stock update via Telegram chat input
- Dashboard visualization in Google Looker Studio

---

## Author

**Mulyadi**
Data Analyst | Operations Analytics | AI Automation

- LinkedIn: [linkedin.com/in/justmulyadi](https://linkedin.com/in/justmulyadi)
- GitHub: [github.com/Mulyadi-Leo](https://github.com/Mulyadi-Leo)

---

*Built with n8n · Groq · Google Sheets · Telegram*
