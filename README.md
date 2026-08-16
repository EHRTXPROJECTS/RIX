# RIX - Recon Intelligence X

Intelligence-Driven Bug Bounty Reconnaissance Framework.

## Platform Support

| Platform | Status |
|---|---|
| Linux AMD64 | Supported |
| Windows AMD64 | Supported |
| macOS Intel | Coming Soon |
| macOS Apple Silicon | Coming Soon |

## Linux Installation

```bash
chmod +x rix-linux-amd64
sudo mv rix-linux-amd64 /usr/local/bin/rix
rix version
rix doctor
```

## Windows

```powershell
.\rix-windows-amd64.exe version
.\rix-windows-amd64.exe doctor
```

## Scan

```bash
rix scan example.com --mode fast
rix scan /path/to/in-scope.txt --mode standard
```

## Authorization

Use RIX only against systems you own or have explicit authorization to test.

## License

RIX Proprietary Software License 1.0.

Copyright (c) 2026 D. N. Janardhan Raju.
