# Installation

## Quick Install (Recommended)

### Install Script

```bash
# Download and install with the install script
curl -sSL https://raw.githubusercontent.com/joelzwarrington/initiative/main/scripts/install.sh | bash
```

### Go Install

If you have Go installed, you can install directly:

```bash
go install github.com/joelzwarrington/initiative@latest
```

## Pre-built Binaries

Download the latest release for your platform from [GitHub Releases](https://github.com/joelzwarrington/initiative/releases).

### Manual Installation

1. Download the appropriate binary for your system
2. Make it executable: `chmod +x initiative`
3. Move to your PATH: `sudo mv initiative /usr/local/bin/`

## Build from Source

### Prerequisites

- Go 1.21 or later
- Git

### Steps

```bash
git clone https://github.com/joelzwarrington/initiative.git
cd initiative
go build
./initiative --help
```

## Verify Installation

```bash
initiative --version
```
