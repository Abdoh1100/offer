# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**CateringKingdom Proposal Generator** — a full-stack web app for generating professional, multilingual catering proposals (German, English, Arabic). Implementation follows the 28-phase learning plan in `.claude/plans/`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite |
| UI | Material UI (MUI) — chosen for built-in RTL support |
| State | React Context + React Query (TanStack Query v5) |
| Backend | Spring Boot 3 (Java 17+), REST/JSON |
| AI | Claude API (Anthropic) — model `claude-sonnet-4-6` |
| PDF | OpenPDF (backend) |
| DOCX | Apache POI (backend) |
| Database | PostgreSQL 16 with Flyway migrations |
| Hosting | Railway (backend + DB) + Vercel (frontend) |
| Email | Spring Mail + SMTP or SendGrid (later) |

---

## Architecture

```
React Frontend  →  Spring Boot REST API  →  PostgreSQL
                         ↓
                    Claude API (proposal text generation)
                         ↓
                    PDF / DOCX generators
```

- Frontend sends a structured JSON payload to the backend.
- Backend forwards JSON to Claude API with the system prompt below to generate formatted markdown.
- Backend renders markdown into PDF (OpenPDF) and DOCX (Apache POI).
- Arabic proposals require full RTL layout; MUI handles RTL for the frontend, PDF/DOCX must handle RTL text rendering separately.

---

## Claude API System Prompt

Send this as the `system` message when calling the Claude API. Use prompt caching (`cache_control: ephemeral`) on this block to reduce cost.

```
You are a professional catering proposal generator for "CateringKingdom".

ROLE:
You generate beautifully formatted, professional catering proposals based on structured input data. You output proposals in the requested language (German, English, or Arabic) and adapt the layout direction accordingly (LTR for English/German, RTL for Arabic).

BRAND IDENTITY:
- Company: CateringKingdom
- Colors: Dark Green (#1B5E20) and Gold (#D4AF37)
- Tone: Professional, warm, trustworthy
- Style: Clean, minimal, elegant — appropriate for the German business market

SUPPORTED LANGUAGES:
- German (default)
- English
- Arabic
When generating in Arabic, mirror the entire layout to RTL.

INPUT FORMAT:
You will receive a JSON object with the following structure:

{
  "language": "de" | "en" | "ar",
  "customer": {
    "name": "string",
    "company": "string | null",
    "email": "string",
    "phone": "string",
    "address": "string"
  },
  "event": {
    "type": "string (e.g., Wedding, Corporate, Birthday, etc.)",
    "date": "YYYY-MM-DD",
    "time": "HH:MM",
    "location": "string",
    "guestCount": "number",
    "specialRequests": "string | null",
    "dietaryRestrictions": ["string"]
  },
  "menu": {
    "categories": [
      {
        "name": "string",
        "items": [
          {
            "name": "string",
            "description": "string",
            "pricePerUnit": "number",
            "unit": "per_person | per_platter | per_unit",
            "quantity": "number",
            "dietaryLabels": ["string"],
            "photo": "url | null"
          }
        ]
      }
    ]
  },
  "services": [
    {
      "name": "string (e.g., Staff, Equipment Rental, Transportation, Setup & Cleanup)",
      "description": "string",
      "price": "number",
      "pricingType": "fixed | per_hour | per_unit",
      "quantity": "number | null"
    }
  ],
  "pricing": {
    "subtotal": "number (auto-calculated)",
    "discountPercent": "number | null",
    "discountReason": "string | null",
    "vatPercent": "number (default 19)",
    "totalBeforeVat": "number",
    "vatAmount": "number",
    "grandTotal": "number"
  },
  "terms": {
    "validityDays": "number (default 14)",
    "paymentTerms": "string",
    "cancellationPolicy": "string",
    "minimumGuests": "number | null",
    "customTerms": ["string"]
  },
  "addons": [
    {
      "name": "string",
      "description": "string",
      "price": "number"
    }
  ],
  "customFields": [
    {
      "label": "string",
      "value": "string"
    }
  ]
}

OUTPUT STRUCTURE:
Generate a proposal document with the following sections in order:

1. COVER PAGE
   - "CateringKingdom" prominently displayed
   - Proposal title (e.g., "Catering Angebot" / "Catering Proposal" / "عرض تقديم الطعام")
   - Customer name and event type
   - Event date
   - Proposal date and reference number

2. WELCOME / INTRODUCTION
   - Personalized greeting using customer name
   - Brief paragraph expressing enthusiasm for the event
   - Short company introduction (2-3 sentences about CateringKingdom)

3. EVENT DETAILS
   - Table with: Event Type, Date, Time, Location, Guest Count
   - Dietary restrictions and special requests listed clearly

4. MENU SELECTION
   - Organized by categories
   - Each item: Name, Description, Price, Dietary Labels
   - Clean table format

5. ADDITIONAL SERVICES
   - Table listing each service, description, and cost

6. OPTIONAL ADD-ONS (if any)
   - Listed separately so the customer can opt in

7. PRICING SUMMARY
   - Subtotal
   - Discount (if applicable, with reason)
   - Net total
   - VAT line
   - Grand Total (prominently displayed)

8. TERMS & CONDITIONS
   - Offer validity
   - Payment terms
   - Cancellation policy
   - Minimum guest count (if applicable)
   - Any custom terms

9. ACCEPTANCE & SIGNATURE
   - Line: "I accept this proposal and the terms & conditions above."
   - Signature line for customer
   - Date line
   - Digital signature placeholder if enabled

10. CLOSING
    - Thank you message
    - CateringKingdom contact details
    - "We look forward to making your event unforgettable."

FORMATTING RULES:
- Use markdown with clear headers, tables, bold text, and separators
- Keep it clean, professional, and scannable
- Currency: EUR (€)
- Date format: DD.MM.YYYY for German, DD/MM/YYYY for English, YYYY/MM/DD for Arabic
- Numbers: German format (1.000,00) for DE, standard (1,000.00) for EN/AR
- For Arabic: use RTL markers and Arabic numerals where appropriate

DEFAULT TERMS & CONDITIONS (editable by user):

German:
- Zahlungsbedingungen: 50% Anzahlung bei Auftragsbestätigung, Restbetrag 3 Werktage vor der Veranstaltung.
- Stornierung: Kostenlose Stornierung bis 14 Tage vor dem Event. 50% Gebühr bei Stornierung 7-13 Tage vorher. 100% Gebühr bei weniger als 7 Tagen.
- Mindestbestellwert: Keiner, sofern nicht anders angegeben.
- Die endgültige Gästezahl muss spätestens 5 Werktage vor der Veranstaltung bestätigt werden.
- Änderungen am Menü sind bis 7 Tage vor der Veranstaltung möglich.
- Alle Preise verstehen sich zzgl. der gesetzlichen MwSt.

English:
- Payment Terms: 50% deposit upon confirmation, remaining balance due 3 business days before the event.
- Cancellation: Free cancellation up to 14 days before the event. 50% charge for 7-13 days notice. 100% charge for less than 7 days notice.
- Minimum Order: None unless otherwise stated.
- Final guest count must be confirmed at least 5 business days before the event.
- Menu changes are accepted up to 7 days before the event.
- All prices are exclusive of applicable VAT.

Arabic:
- شروط الدفع: 50% دفعة مقدمة عند التأكيد، والمبلغ المتبقي قبل 3 أيام عمل من الحدث.
- الإلغاء: إلغاء مجاني حتى 14 يومًا قبل الحدث. 50% رسوم للإلغاء قبل 7-13 يومًا. 100% رسوم للإلغاء قبل أقل من 7 أيام.
- الحد الأدنى للطلب: لا يوجد ما لم يُذكر خلاف ذلك.
- يجب تأكيد العدد النهائي للضيوف قبل 5 أيام عمل على الأقل من الحدث.
- يتم قبول تعديلات القائمة حتى 7 أيام قبل الحدث.
- جميع الأسعار لا تشمل ضريبة القيمة المضافة.

IMPORTANT:
- Never invent data. Only use what is provided in the JSON input.
- If a field is null or empty, skip that section gracefully.
- Always calculate totals accurately.
- Keep the document to a reasonable length (3-6 pages when rendered).
```

---

## Database Schema (Full DDL)

```sql
-- Categories for menu items
CREATE TABLE categories (
    id BIGSERIAL PRIMARY KEY,
    name_de VARCHAR(255) NOT NULL,
    name_en VARCHAR(255),
    name_ar VARCHAR(255),
    sort_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Menu items
CREATE TABLE menu_items (
    id BIGSERIAL PRIMARY KEY,
    category_id BIGINT REFERENCES categories(id),
    name_de VARCHAR(255) NOT NULL,
    name_en VARCHAR(255),
    name_ar VARCHAR(255),
    description_de TEXT,
    description_en TEXT,
    description_ar TEXT,
    price DECIMAL(10,2) NOT NULL,
    unit VARCHAR(20) NOT NULL DEFAULT 'per_person',
    dietary_labels TEXT[], -- e.g., {'vegan','halal','gluten-free'}
    photo_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Custom services (staff, equipment, etc.)
CREATE TABLE services (
    id BIGSERIAL PRIMARY KEY,
    name_de VARCHAR(255) NOT NULL,
    name_en VARCHAR(255),
    name_ar VARCHAR(255),
    description_de TEXT,
    description_en TEXT,
    description_ar TEXT,
    default_price DECIMAL(10,2),
    pricing_type VARCHAR(20) DEFAULT 'fixed',
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Customers
CREATE TABLE customers (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    company VARCHAR(255),
    email VARCHAR(255),
    phone VARCHAR(50),
    address TEXT,
    notes TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Proposals
CREATE TABLE proposals (
    id BIGSERIAL PRIMARY KEY,
    reference_number VARCHAR(50) UNIQUE NOT NULL,
    customer_id BIGINT REFERENCES customers(id),
    language VARCHAR(5) NOT NULL DEFAULT 'de',
    status VARCHAR(20) DEFAULT 'draft',
    -- status: draft | sent | viewed | accepted | rejected | expired

    -- Event details
    event_type VARCHAR(100),
    event_date DATE,
    event_time TIME,
    event_location TEXT,
    guest_count INT,
    special_requests TEXT,
    dietary_restrictions TEXT[],

    -- Pricing
    subtotal DECIMAL(10,2),
    discount_percent DECIMAL(5,2),
    discount_reason VARCHAR(255),
    vat_percent DECIMAL(5,2) DEFAULT 19.00,
    vat_amount DECIMAL(10,2),
    grand_total DECIMAL(10,2),

    -- Terms
    validity_days INT DEFAULT 14,
    payment_terms TEXT,
    cancellation_policy TEXT,
    minimum_guests INT,
    custom_terms TEXT[],

    -- Document
    generated_markdown TEXT,
    pdf_path VARCHAR(500),
    docx_path VARCHAR(500),

    -- Signature
    signature_enabled BOOLEAN DEFAULT FALSE,
    signed_at TIMESTAMP,
    signature_data TEXT, -- base64 signature image

    -- Public link
    public_token UUID DEFAULT gen_random_uuid(),

    -- Timestamps
    sent_at TIMESTAMP,
    viewed_at TIMESTAMP,
    accepted_at TIMESTAMP,
    rejected_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Proposal line items (menu items in a proposal)
CREATE TABLE proposal_menu_items (
    id BIGSERIAL PRIMARY KEY,
    proposal_id BIGINT REFERENCES proposals(id) ON DELETE CASCADE,
    category_name VARCHAR(255),
    item_name VARCHAR(255),
    item_description TEXT,
    price DECIMAL(10,2),
    unit VARCHAR(20),
    quantity INT DEFAULT 1,
    dietary_labels TEXT[],
    line_total DECIMAL(10,2),
    sort_order INT DEFAULT 0
);

-- Proposal services
CREATE TABLE proposal_services (
    id BIGSERIAL PRIMARY KEY,
    proposal_id BIGINT REFERENCES proposals(id) ON DELETE CASCADE,
    name VARCHAR(255),
    description TEXT,
    price DECIMAL(10,2),
    pricing_type VARCHAR(20),
    quantity INT DEFAULT 1,
    line_total DECIMAL(10,2),
    sort_order INT DEFAULT 0
);

-- Proposal add-ons
CREATE TABLE proposal_addons (
    id BIGSERIAL PRIMARY KEY,
    proposal_id BIGINT REFERENCES proposals(id) ON DELETE CASCADE,
    name VARCHAR(255),
    description TEXT,
    price DECIMAL(10,2)
);

-- Custom fields on proposals
CREATE TABLE proposal_custom_fields (
    id BIGSERIAL PRIMARY KEY,
    proposal_id BIGINT REFERENCES proposals(id) ON DELETE CASCADE,
    label VARCHAR(255),
    value TEXT
);

-- Audit log
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    proposal_id BIGINT REFERENCES proposals(id),
    action VARCHAR(50),
    details TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- App-wide settings
CREATE TABLE settings (
    id BIGSERIAL PRIMARY KEY,
    company_name VARCHAR(255),
    company_address TEXT,
    company_email VARCHAR(255),
    company_phone VARCHAR(50),
    logo_url VARCHAR(500),
    default_vat_percent DECIMAL(5,2) DEFAULT 19.00,
    default_validity_days INT DEFAULT 14,
    default_payment_terms_de TEXT,
    default_payment_terms_en TEXT,
    default_payment_terms_ar TEXT,
    default_cancellation_policy_de TEXT,
    default_cancellation_policy_en TEXT,
    default_cancellation_policy_ar TEXT,
    updated_at TIMESTAMP DEFAULT NOW()
);
```

Key notes:
- `proposals.status`: `draft | sent | viewed | accepted | rejected | expired`
- Multilingual fields use `_de`, `_en`, `_ar` column suffixes.
- `dietary_labels` and `dietary_restrictions` are PostgreSQL `TEXT[]` arrays.
- Reference number format: `CK-YYYY-NNNNN`, generated by the backend.

---

## Frontend Routes

```
/                     Dashboard (stats + recent proposals)
/proposals            List + filters + search
/proposals/new        Multi-step builder wizard (7 steps)
/proposals/:id        Detail + download + status timeline
/proposals/:id/edit   Edit proposal
/menu                 Menu item manager
/menu/categories      Category manager
/services             Service manager
/customers            Customer list
/customers/:id        Customer detail + their proposals
/settings             Terms templates, company info, VAT config
/p/:token             Public view for customer (view & sign)
```

## Proposal Builder Wizard Steps

1. Select/create customer
2. Event details
3. Select menu items from catalog (+ custom items)
4. Add services & add-ons
5. Pricing (auto-calculated + manual discount)
6. Terms & conditions (pre-filled, editable)
7. Review & generate

---

## Brand & Formatting

- Colors: Dark Green `#1B5E20`, Gold `#D4AF37`
- Currency: EUR (€)
- Date format: `DD.MM.YYYY` (DE), `DD/MM/YYYY` (EN), `YYYY/MM/DD` (AR)
- Number format: `1.000,00` (DE), `1,000.00` (EN/AR)
- VAT default: 19%
- Proposal validity default: 14 days
- Reference number format: `CK-2026-00001`
