# Contributing to MetadataKiller API

Thank you for your interest in contributing to MetadataKiller API. This project exists to protect journalists and their sources in Nigeria and West Africa. Every contribution — code, documentation, translation, or bug report — makes a real difference.

---

## Before You Start

Please open an issue before submitting a pull request. This allows us to discuss the change and ensure it aligns with the project's security design and goals.

For security vulnerabilities, do **not** open a public issue. See the [Threat Model](THREAT_MODEL.md) for responsible disclosure instructions.

---

## Core Design Constraints

All contributions must maintain these non-negotiable principles:

**1. Zero persistent storage**
The server must never store document contents beyond the processing window. Any contribution that adds persistent document storage will not be accepted regardless of its other merits.

**2. Zero identity logging**
The server must never log IP addresses, user agents, or any information that could identify a person uploading a document. Rate limiting must use anonymized, non-persistent fingerprints.

**3. MIT license**
All contributions must be compatible with the MIT license. Do not introduce dependencies with incompatible licenses.

**4. Open source only**
All dependencies must be open source. No proprietary APIs, no commercial services, no external data sharing.

---

## How to Contribute

### Reporting Bugs
- Open a GitHub issue with the label `bug`
- Describe the file type, the metadata that was not removed, and the expected vs actual behavior
- Do not include real sensitive documents in bug reports — use synthetic test files

### Suggesting New File Formats
- Open a GitHub issue with the label `enhancement`
- Specify the file format, the metadata fields it contains, and the open-source library you recommend for handling it

### Improving Documentation
- Documentation improvements are always welcome
- Translations of the README and user guide into French, Hausa, Yoruba, Igbo, or other West African languages are especially valued — open an issue with the label `translation`

### Code Contributions
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Write tests for your change — the test suite must maintain 90%+ coverage
4. Ensure your change does not introduce any new logging of user data or document contents
5. Submit a pull request with a clear description of what the change does and why

---

## Development Setup

```bash
git clone https://github.com/Bright688/metadatakiller-api
cd metadatakiller-api
docker compose up --build
```

Run the test suite:

```bash
docker compose exec api pytest --cov=app tests/
```

---

## Code Style

- Python: follow PEP 8. Use `black` for formatting.
- All functions must have docstrings.
- No secrets, credentials, or real document samples in the repository.

---

## Who Should Contribute

This project particularly welcomes contributions from:

- Developers based in Nigeria and West Africa who understand the local journalism context
- Security researchers with experience in digital forensics and metadata analysis
- Journalists and newsroom technologists who can provide feedback on real-world usability
- Translators who can localize the interface and documentation into West African languages

---

## Code of Conduct

This project is built to protect vulnerable people. All contributors are expected to treat each other and the project's intended users — journalists, activists, and their sources — with respect. Contributions that undermine the security design of the tool, introduce surveillance capabilities, or compromise the safety of users will be rejected and reported.

---

*MetadataKiller API is dedicated to the journalists of the Foundation for Investigative Journalism, Premium Times, and every Nigerian newsroom whose work makes this tool necessary.*
