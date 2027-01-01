# ValidateFile

ValidateFile is a **.NET 11 Razor Pages + MVC application** for validating, transforming, and processing **EDIFACT and XML documents** (OIOUBL, OIOXML, PEPPOL BIS, cXML, xCBL, NemKonto). It provides a modular validation pipeline with schema validation, Schematron business rules, and XSLT presentation transforms. All six solution projects target .NET 11.

## Public URL and search visibility

The new site defaults to `https://preview.validatefile.dk`. Set the environment variable `VALIDATEFILE_SiteConfiguration__BaseUrl` to the deployment's public HTTP(S) origin (without a path) to override it. Canonical and social URLs, structured data, `/sitemap.xml`, and `/robots.txt` use this origin rather than the request host. The sitemap's page list and dates are maintained in `ValidateFile/wwwroot/sitemap.xml`; its locations are rewritten for the configured origin when served.

Search crawlers, including generative-search crawlers, can access public pages. The robots policy blocks selected training and scraping crawlers, but compliance depends on each crawler and does not guarantee indexing or citation. After moving the new site to `https://validatefile.dk`, set the production origin and configure a permanent Cloudflare redirect from preview to matching production paths, preserving query strings. Keep preview DNS and TLS active for the redirects.

## Key Attribution

- **OIOUBL parser, schemas, schematron validation, and stylesheets** are derived from the OpeneBusiness repository at https://git.erst.dk/openebusiness
- **EDIFACT stream reader** is based on the reader by MartinK at https://github.com/8/Edifact
- **Schema stream analyzer** is based on "Parsing XML Schemas in .NET" by Robert Muehsig at https://blog.codeinside.eu/2016/03/06/parsing-xml-schemas-in-dotnet/
- **EDIFACT and EANCOM XML schemas** are derived from the Microsoft Integration repository at https://github.com/microsoft/Integration/tree/master/BizTalk%20Server/Schema

## Features

- **Document-family aware validation pipelines** for UBL, XML, and EDIFACT
- **Schema validation** (XSD/DTD depending on format)
- **Schematron validation** with format-specific parser selection
- **XSLT presentation transform** to HTML for supported document types
- **EDIFACT previews** for the original source, formatted source (one segment per line), generated XML, and styled document. Pretty print and XML generation do not validate the document; parsing or conversion can still fail. Styled previews are validated, with warnings visible without blocking the preview.
- **EDIFACT validation results** show the version/release, controlling agency and association code from each UNH next to the filename (for example, `D93A UN EAN007`). These values remain visible if schema selection or validation fails, provided the source can be decoded.
- **UBL PDF attachments** can be opened from the file actions after the document passes schema and Schematron validation. The XML is re-uploaded and revalidated for each preview; files are not retained. Uploads are limited to 5 MiB, and browser popup settings may block the PDF tab. PDF signatures are checked but the PDF contents are not security-scanned.
- **Razor Pages + MVC UI/API** for upload and validation result rendering
- **Comprehensive test suite** (unit, integration, architecture, shared test data)
- **Performance tooling** with a dedicated benchmark project (`BenchmarkSuite1`)

## Recent Solution Changes (0.6.0)

- **Refactored to `IOptionsSnapshot<T>` pattern** for runtime-reloadable configuration with per-request snapshots (see `Documentation/IOptionsSnapshot-Migration-Guide.md`)
- Added strongly-typed **`RateLimitPolicyOptions`** model with Fixed and Sliding window policy configuration in `appSettings.json`.
- Corrected **ASP.NET Core middleware pipeline order** for proper authorization placement.
- Switched `UblValidatorConfiguration` Regex cache to **`RegexOptions.NonBacktracking`** for O(n) DFA matching.
- Refactored EDIFACT data model to **allocation-free structs** (`ComponentList`, `EdifactMessageComponent`, `EdifactMessageElement`).
- Optimized **`EdifactStreamReader`** decoding with preallocated buffers and a persistent `Decoder` instance.
- Added **`.bak` file support** in Dropzone accepted file types.
- Fixed **EDIFACT XML writer** null safety in `EdifactXmlMapper`.
- Added XSLT-based Schematron rules for **xCBL 4.0 Invoice** validation.
- Added a dedicated **xCBL 3.5 Schematron** resource folder.
- Enabled **Schematron validation for xCBL 4.0 invoices**.
- Renamed parser from `SchematronParseCXML` to `SchemaTronParseXML` and aligned references.
- Improved Schematron/XSL output quality, including **F-LIB228 evaluated value reporting**.
- Fixed cXML order assertion reports so missing item details are displayed as validation findings.
- Added EDIFACT upload detection, character-set-aware segment formatting, and previews of source, formatted source, generated XML, and styled output; styled-preview warnings remain visible without blocking previews.
- Separated EDIFACT warning-only results from blocking validation errors and improved preview diagnostics.
- Added UBL embedded-PDF previews after schema and Schematron validation. Each preview re-uploads and revalidates the XML; uploads are limited to 5 MiB, files are not retained, and PDF signatures are checked but contents are not security-scanned.

For complete release notes, see `ValidateFile/wwwroot/Resources/Content/CHANGELOG.md`.

## Supported Formats (Current State)

ValidateFile provides comprehensive validation and rendering support for multiple EDI and XML business document standards. Each format has dedicated documentation with supported versions, document types, and validation features. Markdown pages are served at `/docs/{pageKey}`; existing `/md/{pageKey}` URLs redirect to the new route.

### Fully Supported Formats

- **[EDIFACT](/docs/formats/edifact)** – Universal EDIFACT coverage with schema validation, targeted business rules for ORDERS, ORDRSP, DESADV, RECADV, INVOIC, and PRICAT; XHTML rendering with collapsible segments
- **[OIOUBL](/docs/formats/oioubl)** – Danish Public-Sector UBL standard with full support for Invoice, CreditNote, Order, OrderResponse, Catalogue, ApplicationResponse, Reminder, and Statement documents
- **[PEPPOL BIS](/docs/formats/peppol)** – Pan-European e-procurement standard with PEPPOL BIS 3.0 Billing, Ordering, Catalogue, and Despatch Advice profiles; EN 16931 compliant
- **[UBL](/docs/formats/ubl)** – Universal Business Language (OASIS) 2.0–2.3 with support for Invoice, Order, CreditNote, DespatchAdvice, ReceiptAdvice, Catalogue, ApplicationResponse, Reminder, and Statement
- **[OpenTrans](/docs/formats/opentrans)** – OpenTrans 2.1 German B2B standard with ORDER, ORDER_RESPONSE, INVOICE, CATALOG, DISPATCHNOTIFICATION, and RECEIPTACKNOWLEDGEMENT support
- **[cXML](/docs/formats/cxml)** – Commerce XML 1.2 for enterprise procurement with PunchOutSetupRequest, OrderRequest, InvoiceDetailRequest, ConfirmationRequest, and CatalogUploadRequest documents
- **[xCBL](/docs/formats/xcbl)** – XML Common Business Library 3.5/4.0 with Invoice, Order, OrderResponse, Catalog, ShippingSchedule, and ReceivingAdvice support
- **[OIOXML](/docs/formats/oioxml)** – Danish legacy UBL 2.0-based format (v0.7) with Invoice, CreditNote, Catalogue, and Order support

### Planned Formats

- **[UN/CEFACT CII](/docs/formats/uncefact-cii)** – Cross-Industry Invoice D16B+ with EN 16931, ZUGFeRD, and Factur-X profiles (schema validation and Schematron rules in development)
- **[GS1 XML](/docs/formats/gs1-xml)** – GS1 BMS 3.x for retail/FMCG supply chains with Order, DespatchAdvice, ReceivingAdvice, and Invoice support (schema validation in development)

### Additional Support

- **NemKonto** – Core payment/receipt/response types supported; PU request/response partial
- **EANCOM** – Configuration present but selection currently disabled pending schema fixes

For detailed per-document readiness, validation rules, and XHTML rendering status, see:
- `ValidateFile.md` – Comprehensive document type checklist
- `ValidateFile/wwwroot/Resources/Content/CheckList.md` – Development roadmap
- Individual format documentation pages linked above

## Solution Structure

```text
dk.looksharp.validateFile
├── ValidateFile                    # Main Razor Pages web application (.NET 11)
├── ValidateFile.Test.Unit          # Unit tests (xUnit)
├── ValidateFile.Test.Integration   # Integration tests
├── ValidateFile.Test.Architecture  # Architecture/dependency tests
├── ValidateFile.Test.Data          # Shared test fixtures/data
└── BenchmarkSuite1                 # BenchmarkDotNet performance benchmarks
```

## Getting Started

### Prerequisites

- **.NET 11 SDK**
- **Visual Studio 2026** (18.4+) or **Visual Studio Code** with C# extension

### Installation

```bash
git clone https://github.com/plykkegaard/dk.looksharp.validateFile.git
cd dk.looksharp.validateFile
dotnet restore
dotnet build
dotnet run --project ValidateFile
```

### Running Tests

```bash
dotnet test
```

## License

Independent project by [Peter Lykkegaard](mailto:plykkegaard@gmail.com).

GNU GENERAL PUBLIC LICENSE - GPLv3, Juni 2007
Clarifies international legal language, adds explicit patent grants, and prohibits "tivoization" (hardware restrictions that prevent users from running modified versions of the software).

---

**Last Updated:** December 2, 2026\
**Application Version:** 0.6.0\
**Framework Version:** .NET 11 (all six solution projects)\


