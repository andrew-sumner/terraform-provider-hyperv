# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Terraform provider for Microsoft Hyper-V that enables remote management of Hyper-V resources (VMs, VHDs, switches) from any platform, including Linux. The provider communicates with Hyper-V hosts via WinRM and executes PowerShell commands remotely.

**Key characteristics:**
- Beta quality code with ongoing work on acceptance tests
- Uses Terraform Plugin SDK v2
- Requires Go 1.21+
- All operations are performed remotely via WinRM - the provider does not need to run on the Hyper-V host itself

## Build and Test Commands

### Building
```bash
# Build and install the provider
make build
# or
go build && go install .
```

### Testing
```bash
# Run unit tests
make test
# or
go test ./...

# Run a specific test
go test -run TestFunctionName ./path/to/package

# Run acceptance tests (requires actual Hyper-V host and creates real resources)
make testacc
# or
TF_ACC=1 go test ./... -v -timeout 120m

# Run integration tests (tagged with //go:build integration)
go test -tags=integration ./...

# Run specific integration test
go test -tags=integration -run TestFunctionName ./path/to/package
```

### Linting
```bash
# Run golangci-lint
golangci-lint run
```

### Generate Documentation
```bash
# Format examples and generate provider docs
go generate
# This runs:
# - terraform fmt -recursive ./examples/
# - go run github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs
```

### Debugging
```bash
# Run provider with debugger support (works with delve)
go run main.go -debug

# Set Terraform log level to see detailed provider logs
set TF_LOG=TRACE  # Windows
export TF_LOG=TRACE  # Linux/Mac

# View PowerShell commands sent via WinRM
set WINRMCP_DEBUG=1  # Windows
export WINRMCP_DEBUG=1  # Linux/Mac
```

## Architecture

### High-Level Structure

The codebase is organized into three main layers:

1. **Provider Layer** (`internal/provider/`): Terraform Plugin SDK v2 resources and data sources
2. **API Layer** (`api/`): Business logic and domain models for Hyper-V operations
3. **Communication Layer** (`api/winrm-helper/`, `api/hyperv-winrm/`): WinRM client management and PowerShell execution

### Key Components

**Provider Layer** (`internal/provider/`):
- `provider.go` - Provider configuration with WinRM connection settings (host, port, credentials, TLS options)
- `resource_hyperv_machine_instance.go` - VM resource (largest file ~65KB)
- `resource_hyperv_vhd.go` - VHD resource
- `resource_hyperv_network_switch.go` - Network switch resource
- `resource_hyperv_iso_image.go` - ISO image resource
- `data_source_*.go` - Data sources for reading existing resources
- `config.go` - Configuration and client initialization

**API Layer** (`api/`):
- `provider.go` - Defines the `Client` interface aggregating all Hyper-V client interfaces
- Domain-specific files: `vm.go`, `vhd.go`, `vm_switch.go`, `iso_image.go`
- VM component files: `vm_network_adapter.go`, `vm_hard_disk_drive.go`, `vm_dvd_drive.go`, `vm_firmware.go`, `vm_processor.go`, `vm_integration_service.go`, `vm_status.go`

**Communication Layer**:
- `api/winrm-helper/` - Low-level WinRM client pool management and PowerShell template execution
  - `client.go` - WinRM connection pooling and PowerShell script execution
  - `provider.go` - Client pool factory
- `api/hyperv-winrm/` - Hyper-V-specific WinRM client implementations
  - `client.go` - Main client that aggregates all Hyper-V operations
  - Individual files for each resource type (vm.go, vhd.go, vm_switch.go, etc.)
- `powershell/` - PowerShell script templating utilities
  - `template.go` - Template rendering for PowerShell scripts
  - `provisioner.go` - PowerShell execution helpers

**PowerShell Execution Flow**:
1. Provider resource (e.g., `resource_hyperv_vhd.go`) calls API layer method (e.g., `api.CreateVhd()`)
2. API layer method calls hyperv-winrm client (e.g., `hyperv-winrm.CreateVhd()`)
3. hyperv-winrm uses `powershell/template.go` to generate PowerShell script from Go template
4. hyperv-winrm calls `winrm-helper.Client` to execute the script
5. winrm-helper gets a WinRM client from the connection pool
6. Script executes remotely on Hyper-V host via WinRM
7. Results are returned as JSON and unmarshaled into Go structs
8. Response propagates back through the layers to the Terraform resource

### WinRM Configuration

The provider supports:
- HTTP/HTTPS connections (default HTTPS on port 5986)
- Multiple authentication methods: Negotiate, NTLM, Kerberos
- TLS configuration with custom certificates
- Connection pooling for performance

### Important Implementation Details

- **Remote execution**: All Hyper-V PowerShell commands run remotely via WinRM, allowing cross-platform provider usage. The provider can run on Linux/Mac and manage a remote Windows Hyper-V host.
- **Connection pooling**: `github.com/jolestar/go-commons-pool/v2` manages WinRM client connections for performance. Connections are reused across operations.
- **Template-based scripts**: PowerShell commands are generated from Go templates (in `powershell/template.go`) to avoid escaping issues between scripting layers.
- **Layer separation**: Clear separation between Terraform SDK resources (`internal/provider/`), business logic (`api/`), and WinRM communication (`api/winrm-helper/`, `api/hyperv-winrm/`).
- **Client interface composition**: `api.Client` interface composes multiple sub-interfaces (HypervVhdClient, HypervVmClient, etc.), implemented by `hyperv-winrm.Client`.

## Testing Notes

- Unit tests use standard Go testing (`*_test.go` files)
- Integration/acceptance tests require the `//go:build integration` build tag at the top of test files
- Integration tests require a real Hyper-V environment configured with WinRM access
- Integration tests create real resources and may incur costs (in cloud scenarios)
- Pre-check function `testAccPreCheck(t *testing.T)` in `internal/provider/provider_test.go` validates environment setup
- Test files without the integration build tag run as unit tests by default

## Environment Variables

Provider configuration can use environment variables:
- `HYPERV_HOST` - Hyper-V host address (default: 127.0.0.1)
- `HYPERV_PORT` - WinRM port (default: 5986)
- `HYPERV_USER` - Username (default: Administrator)
- `HYPERV_PASSWORD` - Password
- `TF_LOG` / `TF_LOG_PROVIDER` - Terraform logging levels (TRACE, DEBUG, INFO, WARN, ERROR)
- `WINRMCP_DEBUG` - Enable WinRM debug output (set to 1 or TRUE)
- `TF_ACC` - Must be set to 1 to enable acceptance tests

## Key Resources

The provider manages four main resource types:

1. **hyperv_network_switch** (`resource_hyperv_network_switch.go`) - Virtual network switches
2. **hyperv_vhd** (`resource_hyperv_vhd.go`) - Virtual hard disks
3. **hyperv_machine_instance** (`resource_hyperv_machine_instance.go`) - Virtual machines with extensive configuration options (network adapters, drives, firmware, processor, integration services)
4. **hyperv_iso_image** (`resource_hyperv_iso_image.go`) - ISO image management

Each resource has corresponding data sources for reading existing resources.
