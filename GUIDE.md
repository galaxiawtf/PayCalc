# PaySlip Pro — Site Objectives & Guide

## Overview

**PaySlip Pro** is a client-side Philippine payslip calculator and generator. It computes gross-to-net salary with all mandatory government deductions (SSS, PhilHealth, Pag-IBIG, optional GSIS), overtime pay, loans, and produces a print-ready payslip — all without a backend server.

---

## Core Objectives

### 1. Instant Payslip Generation
- Input salary details → get a complete payslip in seconds
- Supports **any salary type**: annual, monthly, weekly, bi-weekly, daily, hourly
- Auto-converts to daily rate for consistent calculation

### 2. Philippine Compliance
Deduction rates follow current Philippine law:

| Deduction | Rate | Legal Basis |
|-----------|------|-------------|
| SSS | 5% employee share | SSS Circular 2024-006 |
| PhilHealth | 5% total ÷ 2 = 2.5% employee share | RA 11223 (Universal Health Care) |
| Pag-IBIG | 2% of salary, **capped at ₱10,000 base** (max ₱200) | HDMF Circular 460 |
| GSIS | 14% (optional) | Government service employees |
| Tax | Withholding tax (manual input) | BIR tax tables |

### 3. Overtime (OT) Support
- Input OT rate multiplier (e.g., 1.25x, 1.5x, 2.0x)
- Input OT hours
- Formula: `(Daily Rate ÷ 8) × OT Rate × OT Hours = OT Pay`
- OT pay adds to gross income; deductions calculated on total gross

### 4. Smart Natural Language Input
Type problems in plain English:
```
Annual salary 360,000, 22 days, OT rate 1.25 for 5 hours
Monthly 25,000 with loan 2000
Daily rate 700 for 25 days, with GSIS
```
The parser:
- Detects salary type from keywords
- Extracts OT rate and hours
- Extracts loan amounts
- Detects GSIS flag
- Auto-fills the form and calculates

### 5. Print-Ready Payslip Output
The generated payslip includes:
- Company header (editable)
- Employee info (name, ID, position, department)
- Pay period dates
- Earnings table (basic pay, OT, total gross)
- Deductions table (SSS, PhilHealth, Pag-IBIG, GSIS, loans, total deductions)
- Net pay with amount in words
- Signature lines (Prepared By, Checked By, Employee)
- Legal retention note (3 years per Omnibus Rules)

### 6. Export Options
- **Print / Save as PDF** — browser print dialog, clean single-page output
- **Download CSV** — spreadsheet-compatible format
- **Step-by-Step** — shows every calculation step for verification

---

## Architecture

```
Single HTML file (index.html)
├── Inline CSS (no external dependencies except Google Fonts)
├── Inline JavaScript (no frameworks, no build step)
├── Client-side only — no server, no data transmission
└── Static hosting ready (Netlify, Vercel, GitHub Pages)
```

### Privacy Model
- **Zero server dependency** — all computation happens in the browser
- **No data storage** — close the tab and all data is gone
- **No network requests** — except Google Fonts (Inter, JetBrains Mono)
- Compliant with Data Privacy Act for handling employee salary data

---

## File Structure

```
payslip-site/
├── index.html          Main application
├── netlify.toml        Netlify configuration
├── _redirects          URL rewrites
├── README.md           Quick start
└── GUIDE.md            This file
```

---

## Usage Flow

### Quick Solve (Natural Language)
1. Type a problem in the text area
2. Click "Parse & Solve"
3. Review the parsed interpretation
4. Payslip generates automatically
5. Print, download CSV, or view step-by-step

### Manual Input
1. Fill in company and employee details
2. Enter daily rate, days worked, OT rate/hours
3. Set loan type and amount if applicable
4. Toggle GSIS if needed
5. Click "Generate Payslip"

### Example Inputs

| Input | Salary Type | OT | Loan | GSIS |
|-------|------------|-----|------|------|
| `Annual 360,000, 22 days, OT 1.25 for 5hrs` | Annual | Yes | No | No |
| `Monthly 25,000, loan 2000` | Monthly | No | Yes | No |
| `Daily 700 for 25 days, with GSIS` | Daily | No | No | Yes |
| `Hourly 90 for 8hrs, 22 days, OT 1.5 for 3hrs` | Hourly | Yes | No | No |
| `Jenny made 12,100 for 22 days` | Auto-detected | No | No | No |

---

## Calculation Formulas

```
Basic Pay       = Daily Rate × Days Worked
Hourly Rate     = Daily Rate ÷ 8
OT Pay          = Hourly Rate × OT Rate × OT Hours
Gross Income    = Basic Pay + OT Pay

SSS             = Gross Income × 0.05
PhilHealth      = Gross Income × 0.05 ÷ 2  (2.5% employee share)
Pag-IBIG        = min(Gross Income, 10,000) × 0.02  (max ₱200)
GSIS            = Gross Income × 0.14  (if enabled)
Tax             = Manual input (BIR withholding amount)
Loan            = Fixed amount OR Gross Income × (percentage ÷ 100)

Total Deductions = SSS + PhilHealth + Pag-IBIG + GSIS + Tax + Loan
Net Income      = Gross Income − Total Deductions
```

---

## Salary Type Conversion

| Input Type | Conversion to Daily Rate |
|------------|-------------------------|
| Annual | `amount ÷ 12 ÷ daysWorked` |
| Monthly | `amount ÷ daysWorked` |
| Weekly | `amount × 52 ÷ 12 ÷ daysWorked` |
| Bi-weekly | `amount × 26 ÷ 12 ÷ daysWorked` |
| Daily | `amount` (used directly) |
| Hourly | `amount × hoursPerDay` |
| Auto-detected | Inferred from amount magnitude |

---

## Deployment

### Netlify (Recommended)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `payslip-site` folder
3. Done — live at `https://your-site.netlify.app`

### GitHub Pages
1. Push `payslip-site/` to a GitHub repo
2. Settings → Pages → Source: main branch
3. Live at `https://username.github.io/repo/`

### Vercel
1. `npx vercel --prod` in the `payslip-site` directory
2. Live at `https://your-project.vercel.app`

---

## Future Enhancements (Roadmap)

- [ ] BIR withholding tax calculator (manual input now)
- [ ] 13th month pay calculator
- [ ] Night differential pay
- [ ] Holiday pay premiums
- [ ] Year-to-date (YTD) tracking
- [ ] Multiple employee batch processing
- [ ] Custom deduction categories
- [ ] Company logo upload
- [ ] Multi-language support (Filipino/English)

---

## Legal Notes

- Payslips should be retained for **at least 3 years** (Omnibus Rules, Book III, Rule X, Sec. 12)
- For kasambahay (household workers), payslips are **mandatory** per RA 10361, Sec. 26
- BIR requires payroll records for **10 years** (RR 17-2013)
- This tool is for **reference only** — verify with DOLE, SSS, PhilHealth, Pag-IBIG, or your payroll officer

---

*Last updated: June 2026*
