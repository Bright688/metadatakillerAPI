# MetadataKiller API

**An open-source REST API that automatically strips all identifying metadata from documents shared by journalists and activists — protecting sources from identification by security services in Nigeria and West Africa.**

---

## The Problem

In May 2024, Foundation for Investigative Journalism (FIJ) reporter **Daniel Ojukwu** was arrested by Nigerian police and held for nine days at the National Cybercrime Center — over a report exposing government corruption. In March 2024, First News editor **Segun Olatunji** was seized by armed men, blindfolded, chained, and held for two weeks. His captors took his phone, forced him to reveal the password, and searched his WhatsApp messages looking for his sources.

In both cases, the goal was identical: **identify who gave information to the journalist.**

Every PDF, Word document, image, and video a source sends to a journalist contains hidden metadata embedded by the device or software that created it:

- The **author's full name** as registered in Microsoft Office
- The **computer username** or hostname identifying the specific machine
- The **organization name** embedded in Office software
- **GPS coordinates** in photos taken on smartphones
- **Creation timestamps** narrowing who had access to a document
- **Internal file paths** such as `\\MINISTRY-FINANCE\Confidential\budget2025.xlsx`

When a source forwards a leaked document to a journalist via WhatsApp or email, **this metadata travels with it** — fully readable by any security service that obtains the file.

---

## The Solution

MetadataKiller API removes all identifying metadata from documents **before a journalist handles them**.

Any journalist can:
1. Go to the web interface
2. Drag and drop a file
3. Download a clean, metadata-free version in under 10 seconds

**No installation. No account. No technical knowledge required.**

---

## Supported File Formats

| Format | Extension | Tool Used |
|--------|-----------|-----------|
| PDF Documents | `.pdf` | pikepdf |
| Word Documents | `.docx` | python-docx |
| Excel Spreadsheets | `.xlsx` | openpyxl |
| Images | `.jpg`, `.png` | ExifTool |
| Video | `.mp4`, `.mov` | ExifTool + FFmpeg |
| Audio | `.mp3` | mutagen |

---

## API Endpoints

```
POST   /v1/clean         Upload a file → receive a metadata-free version
POST   /v1/inspect       Upload a file → receive a JSON report of all metadata found
POST   /v1/clean-batch   Upload up to 20 files → receive a ZIP of cleaned files
GET    /v1/health        Service health check
```

### Example: Clean a PDF

```bash
curl -X POST "https://your-instance.com/v1/clean" \
  -F "file=@leaked_document.pdf" \
  --output clean_document.pdf
```

### Example: Inspect Metadata Before Cleaning

```bash
curl -X POST "https://your-instance.com/v1/inspect" \
  -F "file=@leaked_document.pdf"
```

Response:
```json
{
  "file": "leaked_document.pdf",
  "metadata_found": {
    "Author": "John Adeyemi",
    "Creator": "Microsoft Word — Ministry of Finance",
    "CreationDate": "2025-03-12T09:45:00",
    "Producer": "Win11 — FINANCE-PC-047",
    "ModDate": "2025-03-14T11:22:00"
  },
  "risk_level": "HIGH",
  "warning": "Author name and organization are embedded. Strip before sharing."
}
```

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| API Framework | Python (FastAPI) |
| PDF Cleaning | pikepdf |
| Office Documents | python-docx, openpyxl |
| Image / Video | ExifTool, FFmpeg |
| Audio | mutagen |
| Task Queue | Celery + Redis |
| Web Interface | Next.js |
| Deployment | Docker Compose |
| License | MIT (fully open source) |

---

## Self-Hosting in 3 Commands

Any newsroom or organization can run their own private instance:

```bash
git clone https://github.com/brightchidozie/metadatakiller-api
cd metadatakiller-api
docker compose up
```

The API is live at `http://localhost:8000`. No configuration required. Files are automatically deleted 60 minutes after processing — nothing is stored permanently.

---

## Security Design

- **No persistent storage**: Files are processed in memory and deleted within 60 minutes. The server stores no document contents.
- **No logging of file contents**: Request logs contain only timestamps and file sizes — never file contents or user identities.
- **No account required**: Journalists use the tool without leaving any identity record with the service.
- **Self-hostable**: Newsrooms can run their own instance on any $5/month VPS, under their own control, in any jurisdiction.
- **Open source**: All code is publicly auditable. No hidden data collection.
- **Security audit**: The project will be submitted to OTF's Red Team Lab for independent security review before public launch.

---

## Who This Protects

**Primary users:** Investigative journalists at Nigerian newsrooms handling leaked documents — including reporters at the Foundation for Investigative Journalism (FIJ), Premium Times, Peoples Gazette, and the International Centre for Investigative Reporting (ICIR).

**Most directly protected:** Sources — government employees, corporate insiders, military personnel, and ordinary Nigerians who provide sensitive information to journalists. Every document processed by MetadataKiller API is a document whose origin cannot be traced by police forensics.

**Secondary users:** Journalists and activists across West Africa — Côte d'Ivoire, Ghana, Senegal, Cameroon — wherever leaked documents pass through digital channels.

---

## Why Existing Tools Are Not Enough

| Tool | Problem |
|------|---------|
| ExifTool | Command-line only. Requires local installation. No web interface. No API. |
| MAT2 | Linux-only. No web service. Cannot be integrated into newsroom workflows. |
| Dangerzone | Requires 2GB+ local Docker install. Cannot be called as an API. |
| Adobe Acrobat | Commercial, expensive, Windows-only. |

MetadataKiller API is the only open-source, self-hostable REST API for metadata stripping — making it the first tool that can be embedded automatically into tiplines, submission forms, and other journalism security tools.

---

## Development Status

| Milestone | Status |
|-----------|--------|
| Repository setup | ✅ Complete |
| Threat model document | 🔄 In progress |
| FastAPI skeleton | 🔄 In progress |
| PDF cleaning (pikepdf) | ⏳ Planned — Month 1 |
| Office documents | ⏳ Planned — Month 2 |
| Image / Video / Audio | ⏳ Planned — Month 2 |
| Async task queue | ⏳ Planned — Month 3 |
| Next.js web interface | ⏳ Planned — Month 4 |
| Python SDK (PyPI) | ⏳ Planned — Month 5 |
| Security audit | ⏳ Planned — Month 6 |
| Public launch | ⏳ Planned — Month 6 |

---

## Contributing

Contributions are welcome. Please read `CONTRIBUTING.md` before submitting a pull request. All contributions must maintain the MIT license and the zero-logging, zero-persistence security design.

---

## Threat Model

A full threat model documenting what MetadataKiller API protects against — and what it explicitly does not protect against — is published at `THREAT_MODEL.md` in this repository.

---

## Contact

**Akaraiwe Bright Chidozie**
Nigerian Developer — Abidjan, Côte d'Ivoire
[akaraiwebright@gmail.com]
[github.com/Bright688](https://github.com/Bright688)


---

## License

MIT License — free to use, modify, and distribute. See `LICENSE` for full terms.

---

*Built in direct response to the arrests of Daniel Ojukwu, Segun Olatunji, Sodeeq Atanda, and every Nigerian journalist whose sources have been exposed through digital evidence.*
