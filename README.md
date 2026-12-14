# Basic FHIR Server

A **FHIR R4 REST server** (HAPI FHIR) backed by a Spring Boot application that
exposes data from a legacy **OpenEMR MariaDB** schema as standards-based FHIR
resources. It is primarily a read/search/export server: each OpenEMR table group
is mapped to a FHIR resource, enriched with the metadata and references that
FHIR clients expect (US Core profiles, `_include`/`_revinclude`, paging).

## Stack & FHIR version

| Concern | Choice |
| --- | --- |
| FHIR version | **R4** (`FhirContext.forR4()`) |
| FHIR library | **HAPI FHIR 8.0.0** (`hapi-fhir-server`, `hapi-fhir-structures-r4`, `hapi-fhir-validation`) |
| Profiles | **US Core** (HL7 US Core Implementation Guide) + FHIR core for resources without a US Core profile |
| Runtime | **Java 17**, **Spring Boot 4.1.0**, Spring Web MVC |
| Persistence | **MariaDB** (legacy OpenEMR schema) via Spring Data JPA + `JdbcTemplate`/`NamedParameterJdbcTemplate` |
| Background jobs | **JobRunr 8.8.2** (used by the bulk-export pipeline) |
| Validation | HAPI `FhirInstanceValidator` + NPM package validation support |
| Formatting | Spotless + Google Java Format |

The FHIR endpoint is mounted at **`/fhir/*`**, so a resource read is served at,
for example, `GET /fhir/Patient/{id}`.

## Covered resources

Each resource is exposed through a HAPI `IResourceProvider` (`@Read` for the
read interaction and `@Search` for search). Profiles are advertised with the
project-local `@SupportedProfiles` annotation, not HAPI's built-in one.

| Resource | Profile(s) | Notes |
| --- | --- | --- |
| `Patient` | `us-core-patient` | Canonical example. Supports `_include`/`_revinclude` and `$export`. |
| `Encounter` | `us-core-encounter` | |
| `Organization` | `us-core-organization` | |
| `AllergyIntolerance` | `us-core-allergyintolerance` | Resolves `_include=AllergyIntolerance:patient`. |
| `Condition` | `us-core-condition`, `us-core-condition-problems-health-concerns`, `us-core-condition-encounter-diagnosis` | Problem list, health concern and encounter-diagnosis categories. |
| `Practitioner` | `us-core-practitioner` | |
| `MedicationRequest` | `us-core-medicationrequest` | |
| `Medication` | FHIR core `Medication` | No US Core profile. |
| `Observation` | `us-core-body-weight`, `us-core-body-height`, `us-core-body-temperature`, `us-core-bmi`, `us-core-blood-pressure` | Also assembles laboratory and smoking-status observations through internal providers. |
| `DiagnosticReport` | FHIR core `DiagnosticReport` | Search-only (no `@Read`). |
| `Coverage` | `us-core-coverage` | |
| `Immunization` | `us-core-immunization` | |
| `Location` | `us-core-location` | |
| `Person` | FHIR core `Person` | |

> Profile URIs live in `mapper/utils/ProfilesConstants`; terminology/system
> URIs live in `mapper/utils/FhirCodeSystemConstants`. They are never inlined.

## Interactions

- **Read** — `GET /fhir/{Resource}/{id}` returns the mapped FHIR resource, or a
  `404 OperationOutcome`/`ResourceNotFoundException` when no record is found.
- **Search** — `GET /fhir/{Resource}?{params}` returns a `Bundle`. Providers
  follow US Core search parameters, and all searches support `_count` and
  `_offset` paging (the repository always pages — there is no unpaged branch).
- **`_include` / `_revinclude`** — supported on the resources where US Core
  references apply (for example `Patient?_revinclude=Observation:patient` and
  `Observation?_include=Observation:patient`). Include resolution is owned by
  the service layer and returned in the bundle.
- **Bulk export** — `Patient/$export` (patient-scoped) and `$export`
  (system-scoped) enqueue a JobRunr job, write NDJSON files under
  `export-job-files/`, and expose `$export-poll` + `download-ndjson` for
  polling and downloading the output.

## Architecture

Per resource the chain is:

```
provider -> service -> repository -> mapper
```

The search path adds a criteria/translator/query trio:

```
provider -> <Resource>SearchCriteria -> <Resource>SearchTranslator
         -> <Resource>SearchQuery -> repository
```

- **Providers** are thin: they build a criteria object from the HAPI search
  parameters, translate it, delegate to the service, and wrap the returned
  `SearchResult` in a `BundleProvider`.
- **Services** own the mapping (canonical → FHIR R4) and `_include`/
  `_revinclude` resolution, returning `SearchResult(primaryResources,
  includedResources, totalElements, currentOffset)`.
- **Repositories** own pagination and the SQL/JPA access to the OpenEMR tables.
  The `*DBRecord` types and their row mappers are the single source of truth for
  columns — the OpenEMR SQL dump is not read or modified.

## Build & test

Always use the Maven wrapper (never bare `mvn`):

```bash
./mvnw compile                              # compile only
./mvnw test                                 # full suite
./mvnw test -Dtest='*ResourceProviderTest'  # provider unit tests only
./mvnw test -Dtest='*ServiceImplTest'       # service unit tests only
./mvnw spotless:apply                       # format (Google Java Format)
```

`spotless:check` runs in the `verify` phase, so `./mvnw verify` fails on
unformatted code — run `spotless:apply` before committing.

## Running the server

The defaults point at a MariaDB running on `localhost:8320` with an `openemr`
database (`src/main/resources/application.yaml`):

```bash
./mvnw spring-boot:run
```

To isolate a run (different DB and ports):

```bash
SERVER_PORT=8081 \
SPRING_DATASOURCE_URL='jdbc:mariadb://localhost:8320/openemr_<yourname>' \
JOBRUNR_DASHBOARD_PORT=8001 \
./mvnw spring-boot:run
```

The FHIR API is then available at `http://localhost:8080/fhir/`.

## Known limitations

- `PatientResourceProviderIntegrationTest` is a Testcontainers test that fails
  with `Table 'test.patient_data' doesn't exist` because no schema/structure
  dump is provisioned for the container database. It is a pre-existing test gap,
  unrelated to the resource implementations.
- `BasicFhirServerApplicationTests` needs a reachable MariaDB at
  `localhost:8320` (Hikari validates on startup and Hibernate resolves the
  dialect from JDBC metadata). It only reads — no DDL or DML.
