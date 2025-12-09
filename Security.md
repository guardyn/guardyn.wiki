# Security

Guardyn is designed with security as the primary concern. This document outlines our security model, threat analysis, and practices.

## Security Principles

1. **Zero Knowledge**: Server cannot access plaintext content
2. **Defense in Depth**: Multiple layers of protection
3. **Minimal Trust**: Assume network and server are compromised
4. **Formal Verification**: Cryptographic protocols are formally analyzed
5. **Transparency**: Open source, reproducible builds

## Threat Model

### What We Protect Against

| Threat | Mitigation |
|--------|------------|
| Network eavesdropping | TLS + E2EE |
| Server compromise | Zero-knowledge architecture |
| Key theft | Forward secrecy, post-compromise security |
| Man-in-the-middle | Key verification (QR/numeric codes) |
| Replay attacks | Message sequence numbers, timestamps |
| Metadata analysis | Padding, traffic shaping (planned) |

### Trust Boundaries

```
┌─────────────────────────────────────────────────────────────────┐
│  TRUSTED: Client Device                                          │
│  • Private keys                                                  │
│  • Decrypted messages                                            │
│  • User credentials                                              │
└─────────────────────────────────────────────────────────────────┘
                           │
                           │ Only encrypted data crosses boundary
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  UNTRUSTED: Network + Server                                     │
│  • Transport layer (TLS protects transit)                        │
│  • Server stores only encrypted blobs                            │
│  • Metadata is minimized                                         │
└─────────────────────────────────────────────────────────────────┘
```

## Cryptographic Security

### Algorithms

| Purpose | Algorithm | Security Level |
|---------|-----------|----------------|
| Signatures | Ed25519 | 128-bit |
| Key Exchange | X25519 | 128-bit |
| Symmetric Encryption | AES-256-GCM | 256-bit |
| File Encryption | ChaCha20-Poly1305 | 256-bit |
| Key Derivation | HKDF-SHA256 | 256-bit |
| Password Hashing | Argon2id | Memory-hard |

### Protocol Security Properties

**X3DH + Double Ratchet (1:1)**:
- ✅ Forward Secrecy
- ✅ Post-Compromise Security
- ✅ Deniability
- ✅ Asynchronous Key Exchange

**OpenMLS (Groups)**:
- ✅ Forward Secrecy (per-epoch)
- ✅ Post-Compromise Security
- ✅ Efficient Member Updates
- ✅ Formal Verification

## Infrastructure Security

### Kubernetes Security

- **Network Policies**: Cilium-based microsegmentation
- **Pod Security**: Non-root containers, read-only filesystems
- **Secrets**: SOPS + Age encryption at rest
- **TLS**: cert-manager for certificate automation

### Build Security

- **Reproducible Builds**: Nix flakes
- **SBOM**: Software Bill of Materials with every release
- **Artifact Signing**: cosign signatures
- **Dependency Scanning**: cargo-audit, trivy

### CI/CD Security

- **Branch Protection**: Required reviews for main
- **Signed Commits**: GPG-verified commits
- **Security Scanning**: CodeQL, cargo-audit
- **Supply Chain**: Pinned dependencies, lock files

## Data Protection

### At Rest

| Data | Protection |
|------|------------|
| Messages | E2EE (client encrypts) |
| Media | Client-side ChaCha20-Poly1305 |
| Metadata | TiKV encryption at rest |
| Secrets | SOPS + Age |

### In Transit

| Connection | Protection |
|------------|------------|
| Client ↔ Server | TLS 1.3 + E2EE |
| Service ↔ Service | mTLS |
| Database connections | TLS |

### Privacy

- **Minimal Metadata**: Only essential routing information
- **No Logging**: Message content never logged
- **Data Retention**: User-controlled (planned)
- **Right to Erasure**: GDPR-compliant deletion

## Secure Development

### Code Review

- All changes require review
- Security-sensitive changes require security review
- Automated checks must pass

### Testing

- Unit tests for crypto functions
- Integration tests for protocols
- Fuzzing for parser security
- E2E tests for user flows

### Dependencies

- Minimal dependency footprint
- Regular security updates
- Automated vulnerability scanning

## Incident Response

### Reporting Vulnerabilities

**Do NOT open public issues for security vulnerabilities!**

Report to: security@guardyn.io (placeholder)

Or use [GitHub Security Advisories](https://github.com/guardyn/guardyn/security/advisories).

### Response Timeline

| Severity | Initial Response | Fix Target |
|----------|------------------|------------|
| Critical | 24 hours | 72 hours |
| High | 48 hours | 1 week |
| Medium | 1 week | 2 weeks |
| Low | 2 weeks | Next release |

## Audit Status

### Planned Audits

| Auditor | Scope | Status |
|---------|-------|--------|
| Cure53 | Application Security | Planned |
| Symbolic Software | Cryptography | Planned |
| Fallible | Mobile Hardening | Planned |

### Formal Verification

| Protocol | Tool | Status |
|----------|------|--------|
| X3DH | ProVerif | In Progress |
| Double Ratchet | Verifpal | In Progress |
| OpenMLS | TLA+ | Uses RFC 9420 analysis |

## Compliance Roadmap

| Standard | Target |
|----------|--------|
| GDPR | Beta |
| SOC 2 Type I | Beta |
| ISO 27001 | Post-GA |

## Security Resources

- [Encryption Architecture](Encryption-Architecture)
- [SECURITY.md](https://github.com/guardyn/guardyn/blob/main/SECURITY.md)
- [Threat Analysis](Threat-Analysis) (planned)

## Contact

For security concerns: security@guardyn.io (placeholder)

For general questions: [GitHub Discussions](https://github.com/guardyn/guardyn/discussions)
