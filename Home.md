# Welcome to Guardyn

<div align="center">

**🛡️ Privacy by Design. Security by Default.**

[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/guardyn/guardyn)
[![License](https://img.shields.io/badge/License-View-green)](https://github.com/guardyn/guardyn/blob/main/LICENSE)
[![Security](https://img.shields.io/badge/Security-Policy-red)](https://github.com/guardyn/guardyn/security/policy)

</div>

---

## What is Guardyn?

**Guardyn** is a privacy-focused secure communication platform built with modern cryptographic standards. We provide end-to-end encrypted messaging, voice/video calls, and group communication with enterprise-grade security.

### ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🔐 **E2EE Messaging** | X3DH + Double Ratchet (Signal Protocol) |
| 👥 **Secure Groups** | OpenMLS (IETF RFC 9420) |
| 📞 **Encrypted Calls** | SFrame for voice/video |
| 📱 **Multi-Device** | Secure sync across all your devices |
| 🏢 **Enterprise Ready** | Audit logs, compliance, key management |

---

## 🚀 Quick Start

```bash
# Clone and enter dev environment
git clone https://github.com/guardyn/guardyn.git
cd guardyn
nix develop

# Start local Kubernetes cluster
just kube-create
just kube-bootstrap
```

📖 **[Full Getting Started Guide →](Getting-Started)**

---

## 📚 Documentation

### For Developers

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Set up your development environment |
| [Architecture Overview](Architecture-Overview) | System design and components |
| [API Reference](API-Reference) | gRPC API documentation |
| [Contributing](Contributing) | How to contribute |

### Security & Cryptography

| Page | Description |
|------|-------------|
| [Encryption Architecture](Encryption-Architecture) | X3DH, Double Ratchet, OpenMLS deep-dive |
| [Security](Security) | Threat model and security practices |

---

## 🔐 Security Highlights

```
┌─────────────────────────────────────────────────────────────┐
│  ZERO KNOWLEDGE ARCHITECTURE                                 │
│                                                              │
│  ✓ Server CANNOT read your messages                         │
│  ✓ Private keys NEVER leave your device                     │
│  ✓ Forward secrecy protects past messages                   │
│  ✓ Post-compromise security protects future messages        │
└─────────────────────────────────────────────────────────────┘
```

**Our Encryption Stack:**
- **1:1 Chats**: X3DH + Double Ratchet (same as Signal)
- **Groups**: OpenMLS (IETF RFC 9420) — better than Matrix's Megolm
- **Media**: ChaCha20-Poly1305 + SFrame

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| Backend | Rust 🦀 |
| Client | Flutter/Dart |
| Protocol | gRPC + Protocol Buffers |
| Database | TiKV + ScyllaDB |
| Messaging | NATS JetStream |
| Infrastructure | Kubernetes |
| Builds | Nix (reproducible) |

---

## 📋 Project Status

| Component | Status |
|-----------|--------|
| Backend Services | ✅ Complete |
| Flutter Client | ✅ Complete |
| E2EE (1:1 messaging) | ✅ Complete |
| E2EE (Group messaging) | ✅ Complete |
| Voice/Video Calls | 🔄 In Progress |
| **Public Beta** | 📅 **Q2 2026** |

---

## 🤝 Get Involved

- 💬 [GitHub Discussions](https://github.com/guardyn/guardyn/discussions) — Questions & Ideas
- 🐛 [Issues](https://github.com/guardyn/guardyn/issues) — Bug Reports
- 🔒 [Security Policy](https://github.com/guardyn/guardyn/security/policy) — Report Vulnerabilities
- 📖 [Contributing Guide](Contributing) — Start Contributing

---

## 📄 License

Guardyn is open source. See [LICENSE](https://github.com/guardyn/guardyn/blob/main/LICENSE) for details.

---

<div align="center">

**Built with 🛡️ by the Guardyn Team**

*Privacy is not a feature. It's a fundamental right.*

</div>
