# CloudDoc Intelligence

**Smart Cloud Document Management**

Upload an invoice PDF, and CloudDoc stores it in AWS S3, reads the text with Apache PDFBox, decides
whether it is an invoice using keyword rules, pulls out the invoice number, vendor, amount, currency
and date, and saves the metadata to PostgreSQL. Everything is scoped to the signed-in user.

---

## Overview

| | |
|---|---|
| Backend | Java 21, Spring Boot 3.3, Maven |
| Database | PostgreSQL (JPA / Hibernate) |
| Storage | AWS S3 (local disk fallback for development) |
| PDF | Apache PDFBox 3 |
| Auth | Spring Security + JWT (BCrypt password hashing) |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Axios, React Router |

---

## Features

- Register and log in; JWT session stored in the browser
- Upload a PDF (10 MB maximum) with drag-and-drop and an upload progress bar
- The PDF is stored in S3 under `documents/{userId}/{uuid}-{filename}`
- Text extraction with PDFBox, run synchronously during the upload request
- **Rule-Based Document Classification**: keyword matching sets the category to `INVOICE` or `OTHER`
- Invoice field extraction with regular expressions: invoice number, vendor, amount, currency, date
- Dashboard with document counts and the most recent uploads
- Documents list with category filters
- Keyword search across file name, category, extracted text, invoice number and vendor
- Document detail view with all metadata and the full extracted text
- Download the original PDF back from storage
- Delete a document, which removes both the stored object and the database row
- Ownership is enforced on every document endpoint: one user can never read another user's files

Not implemented, on purpose: OCR, AI/LLM extraction, DOCX or TXT support, background queues,
Docker, CI/CD, admin roles, analytics.

---

## Architecture

```
                 React Frontend
                       |
                       | REST API (JWT)
                       v
                Spring Boot API
                 /           \
                /             \
               v               v
        PostgreSQL            AWS S3
        Metadata            PDF Storage
               \
                \
                 v
              PDFBox
                 v
       Text + Invoice Data
```

Longer walkthrough in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

Backend packages: `controller` → `service` → `repository` → `entity`, plus `dto`, `security`,
`config` and `exception`.

---

## How it works

1. `POST /api/documents/upload` receives the multipart file and validates it: not empty, PDF
   extension or content type, `%PDF` magic bytes, at most 10 MB.
2. The bytes are written to S3 under a unique key derived from the user id and a UUID.
3. PDFBox loads the same bytes and extracts the text.
4. `DocumentClassifier` looks for invoice keywords (`invoice`, `invoice number`, `total`, `amount`,
   `vendor`, and similar). A strong match, or three supporting matches, sets `category = INVOICE`.
5. `InvoiceExtractor` runs regular expressions for the invoice number, vendor, total amount,
   currency and date. **Any field that is not found is stored as `null` — nothing is invented.**
6. The metadata row is saved to PostgreSQL and returned to the browser, which shows the result
   straight away.

If step 3 or later fails, the file stays in storage and the document is saved with
`status = FAILED`, so nothing is silently lost.

---

## Database

Two tables, created automatically by Hibernate (`ddl-auto: update`).

**users**

| column | type | notes |
|---|---|---|
| id | bigserial | primary key |
| name | varchar(120) | |
| email | varchar(180) | unique |
| password | varchar(100) | BCrypt hash, never returned by the API |
| created_at | timestamp | |

**documents**

| column | type | notes |
|---|---|---|
| id | bigserial | primary key |
| user_id | bigint | owner, foreign key to `users` |
| file_name | varchar(260) | |
| file_type | varchar(100) | always `application/pdf` in this MVP |
| file_size | bigint | bytes |
| s3_key | varchar(512) | `documents/{userId}/{uuid}-{filename}` |
| category | varchar(20) | `INVOICE` or `OTHER` |
| status | varchar(20) | `UPLOADED`, `PROCESSED` or `FAILED` |
| extracted_text | text | truncated at 200,000 characters |
| invoice_number | varchar(120) | nullable |
| vendor | varchar(240) | nullable |
| amount | numeric(19,2) | nullable |
| currency | varchar(8) | `INR`, `USD`, `EUR`, `GBP`, nullable |
| document_date | date | nullable |
| created_at | timestamp | |

---

## API

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | public | Create an account, returns a JWT |
| POST | `/api/auth/login` | public | Sign in, returns a JWT |
| GET | `/api/auth/me` | JWT | Current user |
| POST | `/api/documents/upload` | JWT | Upload and process a PDF |
| GET | `/api/documents` | JWT | List the caller's documents |
| GET | `/api/documents/{id}` | JWT | One document, including extracted text |
| GET | `/api/documents/{id}/download` | JWT | Stream the original PDF back |
| DELETE | `/api/documents/{id}` | JWT | Delete the object and the row |
| GET | `/api/documents/search?keyword=` | JWT | Keyword search |

Errors come back as JSON: `{ "timestamp", "status", "error", "message" }`.

---

## AWS S3

Set these environment variables and the backend uses S3:

```
AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_S3_BUCKET=clouddoc-documents
```

Setup:

1. Create a bucket, block all public access (files are always served through the API, never
   directly from the bucket).
2. Create an IAM user with programmatic access and a policy allowing `s3:PutObject`,
   `s3:GetObject` and `s3:DeleteObject` on `arn:aws:s3:::your-bucket/*`.
3. Export the four variables above before starting the backend.

If any of the four is missing, the backend logs a warning and falls back to writing files under
`LOCAL_STORAGE_DIR` (default `./storage`) so development still works. The active backend is printed
at startup. Credentials are only ever read from the environment; none are committed to this repo.

---

## Local setup

**Requirements:** Java 21, Maven 3.9+, Node 18+, PostgreSQL 14+.

```bash
# 1. Database
createdb clouddoc

# 2. Environment
cp .env.example .env      # then edit the values

# 3. Backend  (http://localhost:8080)
cd backend
export DATABASE_URL=jdbc:postgresql://localhost:5432/clouddoc
export DATABASE_USERNAME=postgres
export DATABASE_PASSWORD=postgres
export JWT_SECRET=replace-with-a-long-random-secret-at-least-32-chars
mvn spring-boot:run

# 4. Frontend  (http://localhost:5173)
cd ../frontend
npm install
npm run dev
```

### Sample files

Three test PDFs are included in [`samples/`](samples):

| File | Expected result |
|---|---|
| `invoice_1245.pdf` | `INVOICE` — `INV-1245`, ABC Technologies Pvt. Ltd., ₹24,500, INR, 18 Aug 2026 |
| `invoice_northwind_usd.pdf` | `INVOICE` — `2026-0091`, Northwind Trading LLC, $1,416.00, USD, 03 Jul 2026 |
| `clinical_note_sample.pdf` | `OTHER` — no invoice keywords, so no invoice fields are extracted |

The second file uses a different layout (`Vendor:` label, `Invoice No.`, `Date of issue`,
`Balance Due`) to exercise the rules beyond the one happy path. Numeric dates are read day-first,
so `03/07/2026` becomes 3 July 2026.

---

## Environment variables

| Variable | Used by | Default |
|---|---|---|
| `DATABASE_URL` | backend | `jdbc:postgresql://localhost:5432/clouddoc` |
| `DATABASE_USERNAME` | backend | `postgres` |
| `DATABASE_PASSWORD` | backend | `postgres` |
| `JWT_SECRET` | backend | development value; **must** be at least 32 characters |
| `JWT_EXPIRATION_MS` | backend | `86400000` (24 h) |
| `AWS_REGION` | backend | empty → local storage |
| `AWS_ACCESS_KEY_ID` | backend | empty → local storage |
| `AWS_SECRET_ACCESS_KEY` | backend | empty → local storage |
| `AWS_S3_BUCKET` | backend | empty → local storage |
| `LOCAL_STORAGE_DIR` | backend | `./storage` |
| `CORS_ALLOWED_ORIGINS` | backend | `http://localhost:5173` |
| `VITE_API_URL` | frontend | `http://localhost:8080` |

---

## Screenshots

Not included in the repository yet. Add PNGs to `docs/screenshots/` and link them here once you
have run the app locally.

---

## Future improvements

- OCR for scanned PDFs (PDFBox only reads embedded text layers)
- Background processing so large uploads return immediately
- DOCX and image support
- Line-item extraction, not just invoice totals
- Presigned S3 URLs so downloads skip the API
- Refresh tokens and password reset
- Full-text search using PostgreSQL `tsvector`
- Automated tests for the extraction rules

---

## License

MIT — see [LICENSE](LICENSE).
