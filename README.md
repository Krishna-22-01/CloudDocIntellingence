# CloudDoc Intelligence — Backend

Spring Boot 3.3 API on Java 21.

## Run

```bash
export DATABASE_URL=jdbc:postgresql://localhost:5432/clouddoc
export DATABASE_USERNAME=postgres
export DATABASE_PASSWORD=postgres
export JWT_SECRET=replace-with-a-long-random-secret-at-least-32-chars

# Optional: enables AWS S3 instead of local disk storage
export AWS_REGION=ap-south-1
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_S3_BUCKET=clouddoc-documents

mvn spring-boot:run
```

The API listens on `http://localhost:8080`. Tables are created on first start
(`spring.jpa.hibernate.ddl-auto=update`).

Watch the startup log for the storage line:

```
Storage backend: AWS S3 (bucket=clouddoc-documents, region=ap-south-1)
```

or, without credentials:

```
AWS S3 is not fully configured - falling back to Local disk (/path/storage) ...
```

## Package layout

```
com.clouddoc
├── CloudDocApplication.java
├── config       SecurityConfig, StorageConfig
├── controller   AuthController, DocumentController
├── dto          request/response records
├── entity       User, Document, DocumentCategory, DocumentStatus
├── exception    ApiException, GlobalExceptionHandler
├── repository   UserRepository, DocumentRepository
├── security     JwtService, JwtAuthenticationFilter, AppUserDetailsService
└── service      AuthService, DocumentService, PdfTextExtractor,
                 DocumentClassifier, InvoiceExtractor,
                 StorageService, S3StorageService, LocalStorageService
```

## Endpoints

```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me

POST   /api/documents/upload          multipart field name: file
GET    /api/documents
GET    /api/documents/{id}
GET    /api/documents/{id}/download
DELETE /api/documents/{id}
GET    /api/documents/search?keyword=
```

## Quick check with curl

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"name":"Test User","email":"test@example.com","password":"secret123"}' \
  | python3 -c 'import sys,json; print(json.load(sys.stdin)["token"])')

curl -s -X POST http://localhost:8080/api/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F 'file=@../samples/invoice_1245.pdf'

curl -s "http://localhost:8080/api/documents/search?keyword=ABC" \
  -H "Authorization: Bearer $TOKEN"
```

## Build a jar

```bash
mvn clean package
java -jar target/clouddoc-intelligence-0.1.0.jar
```
