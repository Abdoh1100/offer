# Here's Everything You Need

---

## 1. System Prompt for Claude (to generate proposals)

```text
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

## 2. Technical Architecture

```text
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                      │
│  ┌─────────────┐ ┌──────────┐ ┌───────────────────────┐ │
│  │ Proposal     │ │ Menu     │ │ Proposal History      │ │
│  │ Builder Form │ │ Manager  │ │ & Status Tracker      │ │
│  └──────┬──────┘ └────┬─────┘ └──────────┬────────────┘ │
│         │              │                  │               │
│  ┌──────┴──────────────┴──────────────────┴─────────┐   │
│  │         Language Switcher (DE / EN / AR)          │   │
│  └──────────────────────┬───────────────────────────┘   │
└─────────────────────────┼───────────────────────────────┘
                          │ REST API (JSON)
┌─────────────────────────┼───────────────────────────────┐
│              BACKEND (Spring Boot)                        │
│  ┌──────────────────────┴───────────────────────────┐   │
│  │              API Controllers                      │   │
│  │  /proposals  /menu-items  /categories  /customers │   │
│  └──────┬───────────┬──────────┬──────────┬─────────┘   │
│         │           │          │          │               │
│  ┌──────┴───┐ ┌─────┴────┐ ┌──┴───┐ ┌───┴────────────┐ │
│  │ Proposal │ │ Menu     │ │Claude│ │ Document Gen   │ │
│  │ Service  │ │ Service  │ │ API  │ │ (PDF + DOCX)   │ │
│  └──────┬───┘ └─────┬────┘ └──┬───┘ └───┬────────────┘ │
│         │           │         │          │               │
│  ┌──────┴───────────┴─────────┴──────────┴─────────┐   │
│  │              PostgreSQL Database                   │   │
│  │  proposals | customers | menu_items | categories  │   │
│  │  services  | templates | audit_log                │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite |
| UI Library | Material UI (MUI) — supports RTL out of the box |
| State Management | React Context + React Query |
| Backend | Spring Boot 3 (Java 17+) |
| API | REST (JSON) |
| AI | Claude API (Anthropic) — proposal text generation |
| PDF Generation | Apache PDFBox or OpenPDF (backend) |
| DOCX Generation | Apache POI (backend) |
| Database | PostgreSQL |
| Hosting | Railway (backend + DB) + Vercel (frontend) |
| Email (later) | Spring Mail + SMTP or SendGrid |

---

## 4. Database Schema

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
```

---

## 5. Step-by-Step Build Plan

### Phase 1 — Foundation (Week 1-2)
| Step | Task |
|---|---|
| 1 | Initialize Spring Boot project with PostgreSQL, JPA, Flyway |
| 2 | Initialize React project with Vite + MUI + i18n (de/en/ar) |
| 3 | Create DB migrations for all tables |
| 4 | Build CRUD APIs: Categories, Menu Items, Services |
| 5 | Build frontend Menu Manager (add/edit/delete items & categories) |

### Phase 2 — Proposal Builder (Week 3-4)
| Step | Task |
|---|---|
| 6 | Build Customer CRUD (API + frontend) |
| 7 | Build Proposal Builder form (multi-step wizard) |
| 8 | Step 1: Select/create customer |
| 9 | Step 2: Event details |
| 10 | Step 3: Select menu items from your catalog + add custom ones |
| 11 | Step 4: Add services & add-ons |
| 12 | Step 5: Pricing (auto-calc + manual discount) |
| 13 | Step 6: Terms & conditions (pre-filled, editable) |
| 14 | Step 7: Review & generate |

### Phase 3 — Document Generation (Week 5)
| Step | Task |
|---|---|
| 15 | Integrate Claude API — send JSON, receive formatted proposal markdown |
| 16 | Build PDF generator (OpenPDF / PDFBox) with brand styling |
| 17 | Build DOCX generator (Apache POI) |
| 18 | RTL support for Arabic documents |
| 19 | Download endpoints for PDF and DOCX |

### Phase 4 — Tracking & History (Week 6)
| Step | Task |
|---|---|
| 20 | Proposal list page with status filters |
| 21 | Status tracker (draft → sent → viewed → accepted/rejected) |
| 22 | Duplicate proposal feature |
| 23 | Edit existing proposal |

### Phase 5 — Signature & Email (Week 7)
| Step | Task |
|---|---|
| 24 | Digital signature pad (react-signature-canvas) |
| 25 | Unique proposal link for customer to view & sign |
| 26 | Email sending integration (optional) |

### Phase 6 — Polish & Deploy (Week 8)
| Step | Task |
|---|---|
| 27 | Responsive design testing (mobile/tablet/desktop) |
| 28 | RTL testing for Arabic |
| 29 | Deploy backend + DB to Railway |
| 30 | Deploy frontend to Vercel |
| 31 | Final testing & bug fixes |

---

## 6. Key React Pages

```text
/                       → Dashboard (recent proposals, stats)
/proposals              → Proposal list + filters + search
/proposals/new          → Proposal builder wizard
/proposals/:id          → Proposal detail + download + status
/proposals/:id/edit     → Edit existing proposal
/menu                   → Menu item manager
/menu/categories        → Category manager
/services               → Service manager
/customers              → Customer list
/customers/:id          → Customer detail + their proposals
/settings               → Terms templates, company info, VAT config
/p/:token               → Public proposal view (for customer to view & sign)
```

---

**You now have everything to start building.** Want me to generate the actual code for any specific part? For example:

1. **Spring Boot project setup** with all entities and APIs?
2. **React project setup** with routing, i18n, and the proposal form?
3. **The Claude API integration** service class?

Just tell me where to start!