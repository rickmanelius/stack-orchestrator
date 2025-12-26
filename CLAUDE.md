# CLAUDE.md - Stack Orchestrator

This document provides guidance for AI assistants working with the Stack Orchestrator codebase.

## Project Overview

Stack Orchestrator (`laconic-so`) is a Python CLI tool that enables building and deployment of the Laconic Stack on a single machine. It orchestrates Docker containers, manages git repositories, and deploys composed systems using docker-compose.

**License:** GNU Affero General Public License v3 (AGPL-3.0)
**Package Name:** `laconic-stack-orchestrator`
**Entry Point:** `laconic-so`

## Repository Structure

```
stack-orchestrator/
├── cli.py                  # Main CLI entry point using Click
├── setup.py                # Package configuration
├── requirements.txt        # Python dependencies
├── tox.ini                 # Flake8 linting configuration
├── app/                    # Core application modules
│   ├── __init__.py
│   ├── base.py             # Base stack classes and registry handling
│   ├── build_containers.py # Container building command
│   ├── build_npms.py       # NPM package building command
│   ├── deploy_system.py    # System deployment command (docker-compose)
│   ├── setup_repositories.py # Git repository cloning command
│   ├── util.py             # Utility functions
│   ├── version.py          # Version command
│   └── data/               # Data files and configurations
│       ├── compose/        # Docker Compose files
│       ├── config/         # Runtime configuration files
│       ├── container-build/ # Container build scripts and Dockerfiles
│       ├── stacks/         # Stack definitions (YAML)
│       ├── container-image-list.txt
│       ├── npm-package-list.txt
│       ├── pod-list.txt
│       └── repository-list.txt
├── docs/                   # Documentation
├── scripts/                # Build and release scripts
└── tests/
    └── smoke-test/         # Basic smoke tests
```

## CLI Commands

The tool provides these main commands (invoked via `laconic-so`):

| Command | Description |
|---------|-------------|
| `setup-repositories` | Clone git repositories needed for a stack |
| `build-containers` | Build Docker container images |
| `build-npms` | Build NPM packages (requires package registry) |
| `deploy-system` | Deploy/manage systems using docker-compose (up/down/ps/exec/logs/port) |
| `version` | Display tool version |

### Global Options

- `--stack <name>`: Specify a stack to operate on
- `--verbose`: Enable verbose output
- `--quiet`: Suppress output
- `--dry-run`: Show what would be done without executing
- `--local-stack`: Use local development paths
- `--debug`: Enable debug mode
- `--continue-on-error`: Don't stop on errors

## Key Concepts

### Stacks

Stacks are defined in `app/data/stacks/<stack-name>/stack.yml` and specify:
- `repos`: Git repositories to clone
- `containers`: Container images to build
- `pods`: Compose components to deploy
- `npms` (optional): NPM packages to build

Example stack configuration:
```yaml
version: "1.0"
name: erc20-watcher
repos:
  - cerc-io/go-ethereum
  - cerc-io/watcher-ts
containers:
  - cerc/go-ethereum
  - cerc/watcher-erc20
pods:
  - go-ethereum-foundry
  - watcher-erc20
```

Available stacks: `erc20`, `erc721`, `fixturenet-eth`, `fixturenet-laconicd`, `mobymask`, `uniswap-v3`, `test`, `package-registry`, `build-support`

### Pods

Pods correspond to Docker Compose files in `app/data/compose/docker-compose-<pod-name>.yml`. Each pod can define one or more services.

### Container Builds

Container builds are defined in `app/data/container-build/<container-name>/`:
- `build.sh`: Custom build script (optional - falls back to `default-build.sh`)
- `Dockerfile`: Container definition

Container images are tagged with `:local` suffix (e.g., `cerc/watcher-erc20:local`).

## Development Setup

### Prerequisites

- Python 3.10+
- Docker 20.10+
- Docker Compose 2.13+
- Python venv package

### Developer Installation

```bash
# Clone repository
git clone https://github.com/cerc-io/stack-orchestrator.git
cd stack-orchestrator

# Create and activate virtual environment
python3 -m venv venv
source ./venv/bin/activate

# Install in editable mode
pip install --editable .

# Verify installation
laconic-so --help
```

### Dependencies

Key Python packages:
- `click`: CLI framework
- `python-on-whales`: Docker API wrapper
- `GitPython`: Git operations
- `python-decouple`: Environment configuration
- `pyyaml`: YAML parsing
- `tqdm`: Progress bars

## Code Conventions

### Style Guidelines

- **Linting:** Flake8 with max line length of 132 characters
- **Complexity:** Max cyclomatic complexity of 25
- **License:** AGPL-3.0 header required on all Python files
- **Python Version:** Target Python 3.7+ compatibility

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CERC_REPO_BASE_DIR` | `~/cerc` | Base directory for cloned repositories |
| `CERC_NPM_REGISTRY_URL` | - | External NPM registry URL |
| `CERC_NPM_AUTH_TOKEN` | - | NPM registry authentication token |
| `CERC_SCRIPT_DEBUG` | - | Enable debug mode in build scripts |

### File Naming Conventions

- Compose files: `docker-compose-<pod-name>.yml`
- Container build dirs: `cerc-<service-name>/`
- Stack dirs: `<stack-name>/` with `stack.yml`

## Testing

### Running Smoke Tests

```bash
# Build the shiv package first
pip install shiv wheel
./scripts/build_shiv_package.sh

# Run smoke tests
./tests/smoke-test/run-smoke-test.sh
```

The smoke test:
1. Tests the version command
2. Clones a sample repository
3. Sets up and builds a test stack
4. Deploys and tears down the test container

## Building Releases

### Creating a Distributable Package

Uses [shiv](https://github.com/linkedin/shiv) to create a single-file executable:

```bash
pip install shiv wheel
./scripts/build_shiv_package.sh
```

Output: `package/laconic-so-<version>`

### Release Process

1. Set `CERC_GH_RELEASE_SCRIPTS_DIR` and `CERC_PACKAGE_RELEASE_GITHUB_TOKEN`
2. Run `./scripts/tag_new_release.sh <major> <minor> <patch>`
3. Run `./scripts/build_shiv_package.sh`
4. Run `./scripts/publish_shiv_package_github.sh <major> <minor> <patch>`
5. Commit the updated version file

## Common Tasks

### Adding a New Stack

1. Create directory: `app/data/stacks/<stack-name>/`
2. Add `stack.yml` with repos, containers, and pods
3. Add `README.md` with usage instructions
4. Create any needed compose files in `app/data/compose/`
5. Create container build directories in `app/data/container-build/`
6. Update list files if adding new items not in an existing stack

### Adding a New Container

1. Create `app/data/container-build/cerc-<name>/`
2. Add `Dockerfile`
3. Optionally add `build.sh` for custom build logic
4. Add to `container-image-list.txt` if globally available
5. Reference in stack's `stack.yml`

### Adding a New Pod

1. Create `app/data/compose/docker-compose-<pod-name>.yml`
2. Add to `pod-list.txt` if globally available
3. Reference in stack's `stack.yml`
4. Add config files to `app/data/config/<pod-name>/` as needed

## Architecture Notes

### Click CLI Framework

The CLI uses Click with a command group pattern. The main `cli` function creates an `Options` context object passed to subcommands via `@click.pass_context`.

### Docker Interactions

- Uses `python-on-whales` for Docker and Docker Compose operations
- Compose files are assembled based on stack/pod configuration
- Cluster names are auto-generated from path hash or specified via `--cluster`

### Stack Loading

Stacks are loaded from YAML files using the `get_parsed_stack_config()` function in `util.py`. The function handles both absolute paths and stack names.

### Include/Exclude Pattern

All commands support `--include` and `--exclude` options for filtering operations:
```bash
laconic-so build-containers --include cerc/go-ethereum,cerc/watcher-erc20
laconic-so deploy-system --exclude ipld-eth-db up
```

## Troubleshooting

### Common Issues

1. **Missing venv**: Install `python3.10-venv` package
2. **Docker permissions**: Ensure user is in docker group
3. **Port conflicts**: Check for existing containers using same ports
4. **NPM build failures**: Ensure package-registry stack is running and `CERC_NPM_AUTH_TOKEN` is set

### Debug Mode

Enable verbose logging:
```bash
laconic-so --verbose --debug <command>
```

Enable script debugging in containers:
```bash
export CERC_SCRIPT_DEBUG=true
laconic-so --debug deploy-system up
```

## Platform Support

- **Fully Supported:** Linux x64, macOS x64
- **Not Supported:** Native ARM64 (x64 emulation may work on ARM64 macOS)
