# Architecture Overview

Guardyn is built as a cloud-native, security-first communication platform. This document provides a high-level overview of the system architecture.

## System Design Principles

1. **Security First**: Every design decision prioritizes security
2. **Zero Trust**: Server cannot access plaintext message content
3. **Kubernetes Native**: Designed for container orchestration
4. **Reproducibility**: Deterministic builds with Nix
5. **Observability**: Full tracing, metrics, and logging

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Clients                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │  Mobile  │  │ Desktop  │  │   Web    │  │   CLI    │        │
│  │(Flutter) │  │(Flutter) │  │(Flutter) │  │  (Rust)  │        │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘        │
└───────┼─────────────┼─────────────┼─────────────┼───────────────┘
        │             │             │             │
        └─────────────┴──────┬──────┴─────────────┘
                             │ gRPC / gRPC-Web
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     API Gateway (Envoy)                          │
│              Load Balancing, TLS Termination, Auth               │
└─────────────────────────────────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Auth Service │    │  Messaging   │    │   Media      │
│              │    │   Service    │    │  Service     │
│ • X3DH Keys  │    │ • Routing    │    │ • Upload     │
│ • Sessions   │    │ • Delivery   │    │ • Streaming  │
│ • Devices    │    │ • History    │    │ • Encryption │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       │    ┌──────────────┼───────────────┐   │
       │    │              │               │   │
       ▼    ▼              ▼               ▼   ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Presence   │    │ Notification │    │   Future     │
│   Service    │    │   Service    │    │  Services    │
└──────────────┘    └──────────────┘    └──────────────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
┌─────────────────────────────────────────────────────────────────┐
│                     Data Layer                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │    TiKV      │  │  ScyllaDB    │  │ NATS JetStream│          │
│  │  (Metadata)  │  │  (Messages)  │  │   (Events)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

## Backend Services

### Auth Service

Handles authentication, device management, and cryptographic key exchange:

- User registration and authentication
- Device enrollment and verification
- X3DH prekey bundle management
- Session management

### Messaging Service

Core message routing and delivery:

- Message routing between users
- Encrypted message storage
- Message delivery receipts
- Conversation management

### Presence Service

Real-time user presence:

- Online/offline status
- Typing indicators
- Last seen timestamps

### Media Service

Encrypted media handling:

- File upload/download
- Media encryption (ChaCha20-Poly1305)
- Streaming support
- Thumbnail generation

### Notification Service

Push notification delivery:

- APNs (iOS)
- FCM (Android)
- Web Push

## Data Layer

### TiKV

Distributed transactional key-value store for:

- User metadata
- Device information
- Prekey bundles
- Session state

### ScyllaDB

High-throughput storage for:

- Encrypted messages
- Media metadata
- Audit logs
- Analytics data

### NATS JetStream

Event streaming for:

- Real-time message delivery
- Presence updates
- Service-to-service communication
- Event sourcing

## Infrastructure

### Kubernetes Architecture

```
Namespaces:
├── platform      # Core infrastructure (Envoy, cert-manager)
├── apps          # Application services
├── data          # TiKV, ScyllaDB
├── messaging     # NATS JetStream
└── observability # Prometheus, Grafana, Loki, Tempo
```

### Local Development (k3d)

- 3 server nodes (control plane)
- 2 agent nodes (workloads)
- Cilium CNI for networking
- Local registry at `guardyn-registry:5000`

## Security Boundaries

```
┌─────────────────────────────────────────────────────────────────┐
│  Client Trust Boundary                                          │
│  • Private keys never leave device                              │
│  • All encryption/decryption happens client-side                │
│  • Key verification via QR/numeric codes                        │
└─────────────────────────────────────────────────────────────────┘
                           │
                           │ Encrypted payloads only
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  Server Trust Boundary                                          │
│  • Cannot decrypt message content                               │
│  • Stores encrypted blobs                                       │
│  • Routes messages based on metadata                            │
│  • Logs are privacy-preserving                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Technology Stack

| Layer | Technology |
|-------|------------|
| Backend Language | Rust |
| Client Framework | Flutter/Dart |
| API Protocol | gRPC + Protocol Buffers |
| Container Runtime | containerd |
| Orchestration | Kubernetes |
| Service Mesh | Cilium |
| Secrets | SOPS + Age |
| Build System | Nix + Cargo |
| CI/CD | GitHub Actions |

## Related Pages

- [Encryption Architecture](Encryption-Architecture)
- [API Reference](API-Reference)
- [Database Schema](Database-Schema)
- [Observability](Observability)
