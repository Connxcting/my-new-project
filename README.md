# WSL2 + Ubuntu Development Environment

A reproducible Windows Subsystem for Linux (WSL2) environment on Ubuntu, used for Linux practice, security tooling, and Python development.

## Environment

- **Host:** Windows (WSL2)
- **Distro:** Ubuntu (installed via `wsl --install`)
- **Install method:** Windows built-in WSL installer — no manual image import

## Setup

```powershell
wsl --install
```

This provisions WSL2 and the default Ubuntu distribution. After reboot, Ubuntu initializes on first launch.

##Verify

```bash
wsl --list --verbose   # from PowerShell: confirm VERSION 2
lsb_release -a         # from Ubuntu: confirm distro + version
```

## Baseline packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl python3 python3-pip build-essential
```

## Use cases

- General Linux practice — shell, permissions, package management
- Security tooling — running and testing utilities in an isolated Linux environment
- Python development — python3 + pip for scripts and small projects
