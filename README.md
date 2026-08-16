# RIX - Recon Intelligence X

**Intelligence-Driven Bug Bounty Reconnaissance Framework**

RIX is a reconnaissance and attack-surface intelligence framework designed to help authorized security researchers turn raw reconnaissance data into prioritized, actionable testing intelligence.

Instead of simply collecting assets, RIX is designed to help answer:

> What should I investigate first, why does it matter, and what should I test?

---

## RIX v1.0.0

The first public release of RIX is distributed as standalone executables.

| Platform | Architecture | Status |
|---|---|---|
| Linux | AMD64 / x86_64 | Supported |
| Windows | AMD64 / x86_64 | Supported |
| macOS Intel | x86_64 | Coming Soon |
| macOS Apple Silicon | ARM64 | Coming Soon |

Python is not required to run the distributed RIX executable.

---

## What RIX Does

Traditional reconnaissance can produce large amounts of raw information that still requires significant manual analysis.

RIX follows an intelligence-oriented workflow:

```text
Target
  |
  v
Reconnaissance
  |
  v
Asset Discovery
  |
  v
Service & Technology Intelligence
  |
  v
Endpoint Intelligence
  |
  v
Evidence & Risk Analysis
  |
  v
Attack-Surface Prioritization
  |
  v
Testing Recommendations
  |
  v
Actionable Report
```

The goal is not simply to discover more assets.

The goal is to help security researchers decide where to spend their testing time.

---

## Core Capabilities

RIX v1.0.0 includes:

- Passive asset discovery
- Live-host identification
- Port discovery
- Service intelligence
- Technology intelligence
- JavaScript intelligence
- Historical URL analysis
- Endpoint discovery and clustering
- Evidence-based scoring
- Attack-surface prioritization
- Attack-path prediction
- OWASP Web testing mappings
- OWASP API testing mappings
- Hunter-oriented testing recommendations
- Screenshot support
- Scan history and comparison
- Structured scan storage
- Actionable HTML reports
- Markdown and JSON export
- Multiple scan modes
- Plain-text target lists
- Environment and dependency diagnostics

---

## Scan Modes

### FAST

Quick reconnaissance and initial attack-surface identification.

```bash
rix scan example.com --mode fast
```

### STANDARD

Balanced reconnaissance and intelligence collection.

```bash
rix scan example.com --mode standard
```

### DEEP

More comprehensive reconnaissance for authorized targets.

```bash
rix scan example.com --mode deep
```

Automatically open the generated report:

```bash
rix scan example.com --mode deep --open-report
```

---

## Target Lists

RIX supports plain-text target files.

Example:

```text
example.com
api.example.com
192.0.2.10
```

Run:

```bash
rix scan targets.txt --mode standard
```

Only include assets that you are explicitly authorized to test.

---

## Linux Installation

Download `rix-linux-amd64` from the latest GitHub Release.

Make it executable:

```bash
chmod +x rix-linux-amd64
```

Optionally install it system-wide:

```bash
sudo mv rix-linux-amd64 /usr/local/bin/rix
```

Verify:

```bash
rix version
```

Check the environment:

```bash
rix doctor
```

Run an authorized scan:

```bash
rix scan example.com --mode standard
```

---

## Windows Installation

Download `rix-windows-amd64.exe` from the latest GitHub Release.

Open PowerShell in the download directory:

```powershell
.\rix-windows-amd64.exe version
```

Check the environment:

```powershell
.\rix-windows-amd64.exe doctor
```

Run an authorized scan:

```powershell
.\rix-windows-amd64.exe scan example.com --mode standard
```

The executable may optionally be renamed to `rix.exe`.

---

## External Reconnaissance Tools

RIX integrates with established reconnaissance tools.

Depending on the selected workflow, RIX may use:

- subfinder
- assetfinder
- httpx
- naabu
- katana
- gau
- nmap
- nuclei

Run:

```bash
rix doctor
```

to determine which dependencies are available on your system.

Required and optional dependencies are reported separately.

---

## Environment Diagnostics

RIX includes a built-in environment checker:

```bash
rix doctor
```

It verifies:

- Operating system
- CPU architecture
- Runtime environment
- External reconnaissance tools
- Bundled configuration resources
- Report directories
- Output-directory permissions

A correctly configured environment reports:

```text
RIX is ready.
```

---

## Intelligence-Oriented Analysis

RIX is designed to move beyond raw reconnaissance output.

Discovered assets can be evaluated using signals such as:

- Exposed services
- Application technologies
- Interesting endpoints
- Authentication surfaces
- Administrative interfaces
- API surfaces
- Historical URLs
- JavaScript-derived information
- Reconnaissance evidence

These signals help prioritize assets and identify relevant areas for manual security testing.

---

## OWASP-Oriented Testing

RIX can associate discovered attack surfaces with relevant testing categories, including areas based on:

- OWASP Web Security Testing
- OWASP Top 10
- OWASP API Security Top 10

RIX does not replace manual security testing.

Its purpose is to help researchers identify promising areas for further investigation.

---

## Reports

RIX produces actionable reports that can help researchers understand:

- Discovered assets
- Attack surface
- Evidence
- Risk and prioritization
- Technologies
- Services
- Endpoints
- Testing recommendations
- Attack paths

Reports are generated locally.

---

## Verify Your Download

Every official RIX release includes `SHA256SUMS.txt`.

### Linux

```bash
sha256sum -c SHA256SUMS.txt
```

### Windows PowerShell

```powershell
Get-FileHash .\rix-windows-amd64.exe -Algorithm SHA256
```

Compare the resulting checksum with the official value in `SHA256SUMS.txt`.

Do not run a binary whose checksum does not match the official release.

---

## Distribution Model

The public RIX repository distributes compiled release binaries.

The complete RIX source code is not publicly distributed.

Official binaries are distributed through the GitHub Releases section of this repository.

Do not trust RIX binaries obtained from unofficial sources.

---

## Authorized Use Only

RIX is intended for:

- Authorized bug bounty programs
- Authorized penetration testing
- Security research in controlled environments
- Systems owned by the researcher
- Training environments where security testing is permitted

Do not use RIX against systems without explicit authorization.

Users are responsible for complying with applicable laws, contracts, program rules, and scope restrictions.

---

## License

RIX is distributed under the **RIX Proprietary Software License 1.0**.

Copyright (c) 2026 D. N. Janardhan Raju.

See `LICENSE` for the complete license terms.

---

## Roadmap

Future releases may include:

- macOS Intel support
- macOS Apple Silicon support
- Additional intelligence engines
- Expanded attack-path reasoning
- Additional service and technology intelligence
- Reporting improvements
- Dependency-management improvements
- Additional platform support

Planned features are subject to change.

---

## Current Release

**RIX v1.0.0**

Release assets:

```text
rix-linux-amd64
rix-windows-amd64.exe
SHA256SUMS.txt
```

---

## Author

**D. N. Janardhan Raju**

Creator and maintainer of **RIX - Recon Intelligence X**

---

## Support the Project

If RIX helps your authorized security research or bug bounty workflow, consider starring the repository and sharing it with other security researchers.

Feedback and responsible security reports are welcome.

---

**Recon -> Intelligence -> Prioritization -> Testing**
