# Getting Started

This guide will help you set up a local development environment for Guardyn.

## Prerequisites

- **Nix** (recommended) - For reproducible development environment
- **Docker** - For containerized services
- **kubectl** - Kubernetes CLI
- **k3d** - Local Kubernetes clusters

## Quick Start with Nix

The recommended way to set up Guardyn is using Nix flakes:

```bash
# Clone the repository
git clone https://github.com/guardyn/guardyn.git
cd guardyn

# Enter the development shell
nix develop

# All tools are now available: rust, kubectl, helm, k3d, sops, cosign
```

## Manual Setup

If you prefer not to use Nix:

### 1. Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup default stable
```

### 2. Install Kubernetes Tools

```bash
# k3d (local Kubernetes)
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### 3. Install Flutter (for client development)

```bash
# Follow Flutter installation guide
# https://docs.flutter.dev/get-started/install
```

## Setting Up the Cluster

```bash
# Create local k3d cluster
just kube-create

# Bootstrap with CRDs and operators
just kube-bootstrap

# Deploy core services
just k8s-deploy tikv
just k8s-deploy scylladb
just k8s-deploy nats

# Verify everything is running
just verify-kube
```

## Building the Backend

```bash
cd backend

# Build all services
cargo build --release

# Run tests
cargo test

# Build Docker images
./build-docker.sh
```

## Running the Client

```bash
cd client

# Get dependencies
flutter pub get

# Run on your platform
flutter run -d linux    # Linux
flutter run -d macos    # macOS
flutter run -d chrome   # Web
flutter run -d android  # Android
flutter run -d ios      # iOS
```

## Development Commands

Guardyn uses `just` as a command runner. Common commands:

```bash
just --list           # Show all available commands
just dev              # Start development environment
just dev-kill         # Stop all local services
just test             # Run all tests
just lint             # Run linters
just build            # Build all components
```

## Next Steps

- [Architecture Overview](Architecture-Overview) - Understand the system design
- [Encryption Architecture](Encryption-Architecture) - Learn about our crypto stack
- [API Reference](API-Reference) - Explore the gRPC APIs
- [Contributing](Contributing) - Start contributing

## Troubleshooting

### Common Issues

**Pods stuck in Pending state**
```bash
kubectl get pvc  # Check for storage issues
```

**SOPS decryption fails**
```bash
# Ensure age key exists
ls infra/secrets/age-key.txt
```

**NATS connection refused**
```bash
# Port forward to access NATS
kubectl port-forward -n messaging svc/nats 4222:4222
```

See [Troubleshooting Guide](Troubleshooting) for more solutions.
