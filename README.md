# HeliosBrick Edge

Release repository for **HeliosBrick Edge Agent** — an on-premise edge computing agent for industrial device monitoring, data collection, and cloud connectivity.

## Download

Pre-built binaries are published as GitHub Releases.

| Platform | Architecture | Package |
|----------|-------------|---------|
| Linux | amd64 | `heliosbrick-edge-agent-<version>-linux-amd64.tar.gz` |
| Windows | amd64 | `heliosbrick-edge-agent-<version>-windows-amd64.zip` |
| macOS | amd64 (Intel) | `heliosbrick-edge-agent-<version>-darwin-amd64.tar.gz` |
| macOS | arm64 (Apple Silicon) | `heliosbrick-edge-agent-<version>-darwin-arm64.tar.gz` |

Each release also includes:

- **Checksum file** (`*-checksums.txt`) — SHA-256 hashes for verifying download integrity.
- **Updater binaries** (`heliosbrick-updater-*`) — standalone self-update tool for each platform.

## Installation

### Linux

```bash
# Download and extract
tar xzf heliosbrick-edge-agent-<version>-linux-amd64.tar.gz

# Enter the directory
cd heliosbrick-edge-agent-<version>-linux-amd64

# Run the agent
./heliosbrick-edge-agent
```

### Windows

```powershell
# Extract the ZIP archive, then run:
.\heliosbrick-edge-agent.exe
```

### macOS

```bash
tar xzf heliosbrick-edge-agent-<version>-darwin-arm64.tar.gz
cd heliosbrick-edge-agent-<version>-darwin-arm64
./heliosbrick-edge-agent
```

## Package Contents

Each release package includes:

```
heliosbrick-edge-agent      # Main agent binary
heliosbrick-updater          # Self-update binary
config/
  config.yml                 # Application configuration
web/                         # Embedded web UI (SPA)
```

## Configuration

Edit `config/config.yml` to adjust:

- **Server**: HTTP/HTTPS port, TLS settings
- **Database**: SQLite or PostgreSQL connection
- **Logging**: Log level, output location

TLS certificates are auto-generated on first startup if not present.

## Default Login

On first run, a default admin account is created:

- **Email**: `admin`
- **Password**: `password`

Change the password immediately after first login.

## Self-Update

The included `heliosbrick-updater` binary checks GitHub for the latest release and performs an in-place update:

```bash
./heliosbrick-updater
```

The updater will:
1. Fetch the latest release from GitHub
2. Download and verify the package checksum
3. Stop the running agent service
4. Replace the binary and web assets
5. Restart the service

## License

Proprietary — Aurevia Technology Co., Ltd.