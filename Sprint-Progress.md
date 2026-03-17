## Sprint 1

**Sprint end-date:** March 31, 2026

### Goals

- [x] Ingest Spec (Paste/Upload/URL) — FR1
- [x] Parse + Bundle + Errors — FR2, FR3
- [x] Components + Properties — FR4, FR5, FR6
- [ ] Styling — ongoing, handled per-feature with CSS
- [ ] Light Testing — ongoing manual testing, no test files yet

### Feature Status

| Feature | Issue | PR | Status |
|---------|-------|----|--------|
| FR1. OpenAPI Specification Input | #10 (closed) | #34 (merged) | Done |
| FR2. OpenAPI Specification Validation | #11 (closed) | #35 (merged) | Done |
| FR3. OpenAPI Specification Parsing/Modeling | #12 (closed) | #36 (merged) | Done |
| FR4. API Metadata Aggregation | #13 | — | In progress |
| FR5. API Endpoint Aggregation | #14 | #37 (merged) | Done |
| FR6. API Data Model Aggregation | #15 | #38 (open) | Done |

### Feature Details

**FR1. OpenAPI Specification Input**
- [x] Paste raw JSON/YAML spec
- [x] Upload spec file
- [x] Fetch spec from URL
- [x] Auto-detect format (JSON vs YAML)

**FR2. OpenAPI Specification Validation**
- [x] Structural checks on parsed spec
- [x] Schema validation via swagger-parser
- [x] Error deduplication with paths
- [x] User-friendly error messages

**FR3. OpenAPI Specification Parsing/Modeling**
- [x] Internal `apiModel` with metadata, endpoints, schemas, servers, tags, security
- [x] Flat endpoint array (one per path + method), sorted by path then method
- [x] Schema name matching via WeakMap identity lookup
- [x] Swagger 2.0 body parameters normalized into OpenAPI 3.x requestBody structure
- [x] Schema `usedBy` tracking (path, method, location)

**FR4. API Metadata Aggregation**
- [x] Basic metadata header (title, version, format, source) rendered in App.jsx
- [ ] Full metadata display (description, contact, license, servers)

**FR5. API Endpoint Aggregation**
- [x] Endpoints grouped by tag with descriptions
- [x] Expandable detail panels (parameters table, request body, color-coded responses)
- [x] Deprecated badge and operationId display
- [x] Search/filter by path, method, summary, operationId, description, tags, and deprecated status
- [x] Expand all / Collapse all controls
- [x] Keyboard accessibility (aria-expanded, Enter/Space, focus-visible)

**FR6. API Data Model Aggregation**
- [x] Schema list with name, type badge, summary, and usage count
- [x] Expandable property tables (name, type, required, description)
- [x] Inline enum value badges with truncation for long lists
- [x] UsedBy endpoint references with color-coded method badges and parsed location labels
- [x] Search/filter by schema name, type, property names, property types/formats/descriptions, and enum values
- [x] Expand all / Collapse all controls
- [x] Keyboard accessibility (aria-expanded, Enter/Space, focus-visible)

### Notes

- All parsing normalizes Swagger 2.0 specs into the OpenAPI 3.x internal model
- No automated tests written yet — manual testing only via dev server and test API fixtures
- Styling is handled per-feature with CSS files; no component library
***

---

## Sprint 2

**Sprint dates:** April 1 – April 28, 2026

### Goals

- [ ] Wire Request Execution — FR9, FR10
- [ ] Auth + Global Config — FR13, FR14
- [ ] Response Display (status/headers/body) — FR12
- [ ] Package as Importable Module
- [ ] Testing
- [ ] FastAPI Demo App + README

### Feature Roadmap

| Feature | Issue | Description |
|---------|-------|-------------|
| FR9. API Request Construction | #18 | Build requests for a selected endpoint — headers, query params, request body |
| FR10. API Request Execution | #19 | Send constructed requests to target server, supporting all HTTP methods |
| FR12. API Response Display | #21 | Display responses with status codes, headers, duration, and body content |
| FR13. Global API Client Configuration | #22 | Configure base URL, timeout, default headers, and retry policies |
| FR14. Global API Client Authentication | #23 | Support API keys, OAuth tokens, basic auth at a global client level |
| Package as Importable Module | — | Bundle the client as a reusable, importable package |
| Testing | — | Automated unit/integration tests for parsing, validation, and UI components |
| FastAPI Demo App + README | — | Sample FastAPI backend for live testing + updated project documentation |

### Planned Work

**Wire Request Execution (FR9 + FR10)**
- [ ] Request construction UI for a selected endpoint (headers, query params, body)
- [ ] Free customization beyond spec constraints for testing purposes
- [ ] Send requests to target server with correct HTTP method
- [ ] Connection handling and timeout support

**Auth + Global Config (FR13 + FR14)**
- [ ] Global client configuration (base URL, timeout, default headers, retry policies)
- [ ] Authentication support (API keys, OAuth tokens, basic auth)
- [ ] Auto-apply global config/auth to all requests unless overridden

**Response Display (FR12)**
- [ ] Display status code, headers, and request duration
- [ ] Body content with pretty-print and raw view options

**Package as Importable Module**
- [ ] Bundle as a reusable, importable package

**Testing**
- [ ] Automated tests for spec parsing and validation
- [ ] UI component tests

**FastAPI Demo App + README**
- [ ] Sample FastAPI backend with OpenAPI spec for live testing
- [ ] Updated project README with setup and usage instructions

### Dependencies

- FR9 (request construction) and FR10 (request execution) are tightly coupled — construction feeds into execution
- FR12 (response display) depends on FR10 being functional
- FR13/FR14 (global config/auth) feed into FR10 as default request settings
- FR7 (endpoint documentation) and FR8 (read-only vs interactive modes) are open issues that may factor into Sprint 2 scope