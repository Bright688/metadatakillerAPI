# Threat Model — MetadataKiller API

> **Status:** In progress. Full threat model will be published by Month 1 of the development period.
> **Last updated:** May 2026
> **Author:** Akaraiwe Bright Chidozie

---

## What MetadataKiller API Protects Against

### 1. Author Identity Exposure via Document Properties
Every PDF and Office document embeds the author's full name, organization name, and computer username in its document properties. MetadataKiller API removes all document properties before the file is returned to the user.

**Threat neutralized:** A security service obtaining a cleaned document cannot extract the author's name, organization, or machine identity from document properties.

### 2. GPS Location Exposure in Photos and Videos
Smartphones embed GPS coordinates in every photo and video by default. A photo of a leaked document taken on a journalist's or source's phone contains the exact latitude and longitude where the photo was taken — potentially identifying the source's location within a government building, office, or home.

MetadataKiller API removes all GPS metadata from JPG, PNG, MP4, and MOV files using ExifTool.

**Threat neutralized:** A security service obtaining a cleaned image cannot extract the location where the photo was taken.

### 3. Device and Software Fingerprinting
Images contain camera model, lens information, firmware version, and software used to edit the photo. Documents contain the software version and operating system used to create them. This information can narrow the identity of a source to a specific device.

MetadataKiller API removes all device and software fingerprinting metadata.

**Threat neutralized:** A security service cannot identify the specific device or software used to create or photograph a document.

### 4. Timestamp Analysis
Creation, modification, and printing timestamps in documents can narrow the window of who had access to a document — potentially reducing a pool of suspects to a handful of people who were present at a specific time.

MetadataKiller API removes all timestamps from processed files.

**Threat neutralized:** A security service cannot use timestamp metadata to narrow the identity of a source.

### 5. Internal Network Path Exposure
Documents saved on corporate or government networks often contain the full internal file path in their metadata — for example: `\\MINISTRY-FINANCE\HR\Confidential\salaries_2025.xlsx`. This path reveals the organization's internal network structure and the specific folder where the document was stored, which can narrow the identity of a source to a small number of authorized users.

MetadataKiller API removes all internal path metadata from processed files.

**Threat neutralized:** A security service cannot use internal file paths to identify the source's organization or department.

---

## What MetadataKiller API Does NOT Protect Against

Understanding the limitations of this tool is as important as understanding its capabilities. MetadataKiller API is not a complete source protection solution. The following threats are explicitly out of scope:

### 1. Content-Based Watermarking
Sophisticated adversaries — including some government intelligence agencies — can embed watermarks in documents by making subtle, invisible variations in text spacing, word choice, line breaks, or punctuation. These watermarks survive metadata removal because they are embedded in the document content itself, not in metadata fields.

**Recommendation:** For documents suspected of content-based watermarking, use Dangerzone (https://dangerzone.rocks) which re-renders documents through a sandboxed pipeline, destroying most content-based watermarks along with all metadata.

### 2. Printer Tracking Dots (Machine Identification Codes)
Colour laser printers embed invisible patterns of tiny yellow dots (Machine Identification Codes, or MICs) in every printed page. These dots encode the printer's serial number and the date and time of printing. If a source photographs a printed document, these dots may be visible in the high-resolution image and can identify the specific printer used.

MetadataKiller API's /v1/inspect endpoint will detect likely MIC patterns and warn the user. The /v1/clean endpoint applies a documented randomization technique that disrupts automated pattern recognition, but MIC removal cannot be guaranteed.

**Recommendation:** Do not photograph printed documents from colour laser printers for the highest-sensitivity sources. Use a black-and-white laser printer or request the document in digital form.

### 3. Device Compromise (Malware)
If the journalist's or source's device is compromised by malware before the document is uploaded to MetadataKiller API, the adversary may already have access to the document's contents and origin. MetadataKiller API operates on documents after they leave the source's device — it cannot protect against compromise of the device itself.

**Recommendation:** Use Tails OS (https://tails.boum.org) for handling the most sensitive documents.

### 4. Network Traffic Analysis
A security service monitoring internet traffic can observe that a journalist is uploading files to MetadataKiller API's endpoint. This reveals that the journalist is processing documents for metadata removal — which may itself be a signal of interest to adversaries.

**Recommendation:** For highest-risk scenarios, access MetadataKiller API through Tor Browser or deploy a private instance on infrastructure not associated with the journalist or newsroom.

### 5. Legal Compulsion of the Server
A government with jurisdiction over the server hosting MetadataKiller API can serve the hosting provider with a legal order demanding access to the server. Because MetadataKiller API stores no file contents and deletes all processed files within 60 minutes, a government obtaining server access will find no document contents. However, server access logs may reveal the timing of uploads.

**Recommendation:** Newsrooms handling the most sensitive documents should deploy a private self-hosted instance on infrastructure in a jurisdiction outside their government's reach.

### 6. Re-identification Through Document Content
MetadataKiller API removes metadata but does not modify document content. If a document contains unique phrasing, formatting, or information that only a small number of people had access to, the document's content itself may identify the source regardless of metadata removal.

**Recommendation:** This is a policy and editorial issue, not a technical one. Newsrooms should consider whether publishing a document's content could identify a source, independent of metadata.

---

## Security Architecture

### No Persistent Storage
All uploaded files are stored in temporary memory during processing. Files are automatically deleted within 60 minutes of processing regardless of whether the user downloads the cleaned version. The database contains no document contents — only request timestamps and file sizes for rate limiting purposes.

### No Identity Logging
MetadataKiller API does not log IP addresses, user agents, or any information that could identify the person uploading a document. Rate limiting is applied using anonymized request fingerprints that are not stored after the request window expires.

### Isolated Processing
File processing occurs inside isolated Docker containers with no network access during the processing step. Uploaded files are never executed — only read by parsing libraries (pikepdf, ExifTool, python-docx, openpyxl, mutagen, FFmpeg).

### Open Source and Auditable
All code is publicly available under the MIT license. Any organization or individual can audit the codebase. The project will be submitted to OTF's Red Team Lab for independent security review before public launch. All audit findings will be published publicly without redaction.

---

## Independent Security Audit

This project will be submitted to the Open Technology Fund's Red Team Lab for an independent security audit prior to public launch. The audit will cover:

- API endpoint security
- File processing pipeline
- Docker container security
- Data deletion verification
- Rate limiting implementation

All findings and their resolutions will be published at `SECURITY_AUDIT.md` in this repository.

---

## Reporting a Vulnerability

If you discover a security vulnerability in MetadataKiller API, please report it responsibly:

**Email:** [akaraiwebright@gmail.com]
**Subject:** `[SECURITY] MetadataKiller API Vulnerability Report`

Please do not open a public GitHub issue for security vulnerabilities. We will acknowledge receipt within 48 hours and publish a fix within 14 days for critical vulnerabilities.

---

*This threat model follows the methodology established by the Electronic Frontier Foundation's Surveillance Self-Defense guide (https://ssd.eff.org) and the Freedom of the Press Foundation's security documentation standards.*
