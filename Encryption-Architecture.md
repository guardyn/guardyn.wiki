# Encryption Architecture

Guardyn implements state-of-the-art end-to-end encryption using proven cryptographic protocols. This document explains our encryption stack in detail.

## Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Guardyn Encryption Stack                      │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: Application                                            │
│  Messages, Media, Voice/Video Calls                              │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: E2EE Protocols                                         │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐    │
│  │ Double Ratchet  │ │    OpenMLS      │ │    SFrame       │    │
│  │   (1:1 Chat)    │ │   (Groups)      │ │   (Media)       │    │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘    │
├─────────────────────────────────────────────────────────────────┤
│  Layer 1: Key Exchange                                           │
│  ┌─────────────────┐ ┌─────────────────┐                        │
│  │      X3DH       │ │   MLS KeyPkg    │                        │
│  └─────────────────┘ └─────────────────┘                        │
├─────────────────────────────────────────────────────────────────┤
│  Layer 0: Cryptographic Primitives                               │
│  Ed25519 │ X25519 │ AES-256-GCM │ HKDF-SHA256 │ ChaCha20        │
└─────────────────────────────────────────────────────────────────┘
```

## Why Not Matrix?

We evaluated the Matrix protocol but chose a different approach:

| Feature | Matrix (Megolm) | Guardyn (OpenMLS) |
|---------|-----------------|-------------------|
| Group Key Mgmt | Sender-key based | Tree-based (TreeKEM) |
| Member Changes | O(n) key sharing | O(log n) updates |
| Formal Proofs | Informal analysis | ProVerif, TLA+ |
| Standard | Custom | IETF RFC 9420 |
| Federation | Required | Not needed |

**Our use case**: Controlled infrastructure with enterprise compliance, not federation.

## 1:1 Messaging: X3DH + Double Ratchet

### X3DH (Extended Triple Diffie-Hellman)

X3DH establishes initial shared secrets asynchronously:

```
Alice                                    Bob
  │                                       │
  │  1. Fetch Bob's Prekey Bundle         │
  │  ◄─────────────────────────────────── │
  │     (IK_B, SPK_B, Sig_B, OPK_B)       │
  │                                       │
  │  2. Generate Ephemeral Key (EK_A)     │
  │                                       │
  │  3. Compute shared secrets:           │
  │     DH1 = DH(IK_A, SPK_B)            │
  │     DH2 = DH(EK_A, IK_B)             │
  │     DH3 = DH(EK_A, SPK_B)            │
  │     DH4 = DH(EK_A, OPK_B)            │
  │                                       │
  │  4. Derive master secret:             │
  │     SK = HKDF(DH1 || DH2 || DH3 || DH4)
  │                                       │
  │  5. Send initial message              │
  │  ─────────────────────────────────►   │
  │     (IK_A, EK_A, OPK_id, ciphertext)  │
```

### Double Ratchet

After X3DH, Double Ratchet provides ongoing encryption with forward secrecy:

```
Symmetric Ratchet (every message):
  chain_key[n+1] = HMAC(chain_key[n], 0x01)
  message_key[n] = HMAC(chain_key[n], 0x02)

DH Ratchet (on reply):
  new_ratchet_key = DH(my_ratchet, their_ratchet)
  derive new chain keys from ratchet
```

**Security Properties**:
- ✅ Forward Secrecy: Past messages secure if keys leak
- ✅ Post-Compromise Security: Future messages secure after refresh
- ✅ Deniability: Cannot prove who sent a message

## Group Messaging: OpenMLS

OpenMLS implements IETF RFC 9420 for group encryption:

### TreeKEM Structure

```
                    [Root Key]
                   /          \
            [Node 1]          [Node 2]
            /      \          /      \
        [Leaf A] [Leaf B] [Leaf C] [Leaf D]
           │        │        │        │
         Alice    Bob     Carol    Dave
```

### Group Operations

**Creating a Group**:
```rust
let mls_group = MlsGroup::new(
    &crypto_provider,
    &group_config,
    credential,
)?;
```

**Adding Members** (O(log n)):
```rust
let commit = mls_group.add_members(
    &crypto_provider,
    &[key_package],
)?;
```

**Sending Messages**:
```rust
let ciphertext = mls_group.encrypt_message(
    &crypto_provider,
    plaintext,
)?;
```

### Why OpenMLS > Megolm

1. **Efficiency**: O(log n) vs O(n) for member changes
2. **Security**: Per-epoch forward secrecy
3. **Standard**: IETF RFC 9420
4. **Verification**: Formal proofs available

## Media Encryption

### File Encryption

Files are encrypted client-side before upload:

```
┌──────────────────────────────────────────────────────┐
│  File Encryption                                      │
│                                                       │
│  1. Generate random file_key (256-bit)               │
│  2. Encrypt: ciphertext = ChaCha20-Poly1305(         │
│        key=file_key, plaintext=file_data)            │
│  3. Upload ciphertext to server                      │
│  4. Share file_key via E2EE message                  │
└──────────────────────────────────────────────────────┘
```

### Voice/Video (SFrame)

Real-time media uses SFrame within WebRTC:

```
┌──────────────────────────────────────────────────────┐
│  SFrame Encryption                                    │
│                                                       │
│  • Keys derived from MLS key schedule                │
│  • Insertable Streams API                            │
│  • Frame-level encryption                            │
│  • Low latency overhead                              │
└──────────────────────────────────────────────────────┘
```

## Key Storage

### Client-Side Storage

| Platform | Storage Method |
|----------|----------------|
| iOS | Secure Enclave + Keychain |
| Android | StrongBox / TEE |
| Desktop | Platform keychain + encrypted file |
| Web | IndexedDB with OPAQUE |

### Key Hierarchy

```
Identity Key (long-term)
    │
    ├── Signed Pre-Key (medium-term, rotated monthly)
    │
    ├── One-Time Pre-Keys (single-use)
    │
    └── Session Keys (per-conversation)
            │
            └── Message Keys (per-message)
```

## Cryptographic Primitives

| Algorithm | Purpose |
|-----------|---------|
| Ed25519 | Digital signatures |
| X25519 | Diffie-Hellman key exchange |
| AES-256-GCM | Symmetric encryption |
| ChaCha20-Poly1305 | File encryption |
| HKDF-SHA256 | Key derivation |
| HMAC-SHA256 | Message authentication |

## Security Verification

### Formal Methods

- **ProVerif**: Protocol analysis for authentication and secrecy
- **TLA+**: State machine verification
- **Verifpal**: Symbolic security analysis

### Audit Trail

- External audits planned: Cure53, Symbolic Software
- Reproducible builds for verification
- Signed release artifacts

## Key Verification

Users verify each other's identity via:

1. **QR Code Scan**: Compare key fingerprints
2. **Numeric Code**: 60-bit safety numbers
3. **Key Transparency**: Append-only log (planned)

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Security Model](Security)
- [Threat Analysis](Threat-Analysis)
