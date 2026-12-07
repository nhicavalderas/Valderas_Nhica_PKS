# 02 · Secure Communication, Burp Suite & Encryption Fundamentals

> **Module path:** `06-collaboration-and-tools/02-secure-communication.md`

---

## Table of Contents

1. [Module 4 — Burp Suite & Vulnerable Testing Environments](#module-4--burp-suite--vulnerable-testing-environments)
2. [Module 6 — Encryption Fundamentals](#module-6--encryption-fundamentals)
3. [PGP Encryption & Key Exchange Workflow](#pgp-encryption--key-exchange-workflow)
4. [External References](#external-references)

---

## Module 4 — Burp Suite & Vulnerable Testing Environments

### Key Definitions

| Tool / Term | Definition |
|-------------|-----------|
| **Burp Suite** | An integrated platform and web security toolkit used by security professionals and bug bounty hunters to test web applications and analyze traffic. |
| **Proxy** | Acts as a middleman intercepting HTTP(S) requests and responses between the browser and the web server, allowing visibility and manual modification. |
| **Repeater** | Enables manual modification and repeated transmission of individual HTTP/WebSocket requests to test specific parameters and multi-step processes. |
| **Intruder** | Automates custom attacks (brute-force, SQLi payloads) using configurable attack types. |
| **Sequencer** | Analyzes the randomness quality in data samples to identify weak session tokens susceptible to prediction. |
| **DVWA** | *Damn Vulnerable Web Application* — a deliberately vulnerable PHP/MySQL app for practicing common web vulnerabilities in a legal, controlled environment. |

---

### Burp Suite Component Map

```
┌──────────────────────────────────────────────────────────┐
│                     BURP SUITE                            │
├────────────┬────────────┬─────────────┬──────────────────┤
│   PROXY    │  REPEATER  │  INTRUDER   │   SEQUENCER      │
│            │            │             │                  │
│ Intercepts │ Manually   │ Automates   │ Analyzes         │
│ browser ↔  │ resend &   │ payloads:   │ randomness of    │
│ server     │ modify     │ • Sniper    │ session tokens   │
│ traffic    │ requests   │ • Battering │                  │
│            │            │   Ram       │                  │
│            │            │ • Pitchfork │                  │
│            │            │ • Cluster   │                  │
│            │            │   Bomb      │                  │
└────────────┴────────────┴─────────────┴──────────────────┘
```

### Intruder Attack Types

| Attack Type | Payload Sets | Use Case |
|-------------|-------------|---------|
| **Sniper** | 1 | Tests one position at a time through a single payload list |
| **Battering Ram** | 1 | Inserts the same payload into all positions simultaneously |
| **Pitchfork** | Multiple (parallel) | Different payloads in different positions simultaneously |
| **Cluster Bomb** | Multiple (cartesian) | All combinations of multiple payload lists |

---

### DVWA Security Levels

| Level | Description |
|-------|-------------|
| **Low** | No security controls — raw, exploitable code |
| **Medium** | Basic defenses that are bypassable with minor effort |
| **High** | Stronger defenses with minor implementation flaws |
| **Impossible** | Secure reference implementation |

> **Legal Notice:** DVWA and similar tools (WebGoat, Metasploitable, HackTheBox) are for **controlled, authorized, legal environments only**. Never use offensive security tools against systems without explicit written permission.

---

## Module 6 — Encryption Fundamentals

### Cryptography Core Principles

| Principle | Description |
|-----------|-------------|
| **Encryption** | Converts plaintext into unreadable ciphertext to secure data. |
| **Authentication** | Verifies the identity of users or systems. |
| **Integrity** | Ensures data remains unaltered during transmission. |
| **Non-repudiation** | Prevents parties from denying actions or messages they performed. |

---

### Hash Functions

A **one-way mathematical algorithm** that converts input data into a unique, fixed-size output string (a *digest*) — computationally impossible to reverse.

```
Input: "password123"
       ↓  SHA-256
Output: "ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f"

Input: "password124"  ← one character changed
       ↓  SHA-256
Output: "... completely different hash ..."   ← avalanche effect
```

| Algorithm | Output Size | Status |
|-----------|-------------|--------|
| MD5 | 128-bit | ❌ Broken (collision attacks) |
| SHA-1 | 160-bit | ❌ Deprecated |
| SHA-256 | 256-bit | ✅ Current standard |
| SHA-3 | 256/512-bit | ✅ Modern alternative |
| bcrypt | Variable | ✅ Recommended for passwords |

---

### Symmetric vs. Asymmetric Encryption

```
SYMMETRIC ENCRYPTION
─────────────────────
Sender ──[Secret Key]──► Encrypt ──► Ciphertext ──► Decrypt ──[Same Secret Key]──► Receiver

ASYMMETRIC ENCRYPTION
─────────────────────
Sender ──[Receiver's PUBLIC Key]──► Encrypt ──► Ciphertext ──► Decrypt ──[Receiver's PRIVATE Key]──► Receiver
```

| Feature | Symmetric | Asymmetric |
|---------|-----------|------------|
| **Keys** | 1 shared secret key | Key pair (public + private) |
| **Speed** | Fast — ideal for large data | Slower — ideal for key exchange |
| **Key Distribution** | Risky (must share secret securely) | Safe (public key can be shared openly) |
| **Use Cases** | Bulk data encryption (AES) | Key exchange, digital signatures, TLS |

---

### Algorithm Reference Tables

#### Asymmetric Algorithms

| Algorithm | Basis | Primary Use |
|-----------|-------|-------------|
| **RSA** | Prime factorization complexity | Encryption & digital signatures (gold standard) |
| **DSA** | Discrete logarithms | Digital signature verification *only* |
| **ECDSA** | Elliptic curve discrete logs | High security with small key sizes; ideal for mobile |

#### Symmetric Algorithms

| Algorithm | Key Size | Status |
|-----------|----------|--------|
| **DES** | 56-bit | ❌ Legacy — broken |
| **3DES** | 112/168-bit | ⚠️ Legacy — being phased out |
| **IDEA** | 128-bit | ⚠️ Legacy block cipher |
| **AES** | 128 / 192 / 256-bit | ✅ **Current global standard** |

---

### Key Exchange — Diffie-Hellman

Allows two parties to establish a shared secret over an **insecure channel** without transmitting the secret itself.

```
Alice                              Bob
  │                                 │
  │── Public values (g, p) shared──►│
  │                                 │
  │ Chooses secret a                │ Chooses secret b
  │ Computes A = g^a mod p          │ Computes B = g^b mod p
  │                                 │
  │──────── Sends A ───────────────►│
  │◄──────── Sends B ───────────────│
  │                                 │
  │ Computes S = B^a mod p          │ Computes S = A^b mod p
  │                                 │
  └──── Both arrive at same S ──────┘
         (shared secret — never transmitted)
```

---

### Transport vs. End-to-End Encryption

| Type | Data Protection | Who Can Read |
|------|-----------------|-------------|
| **Transport Encryption (HTTPS/TLS)** | Data in transit between device and server | Server can decrypt and read content |
| **End-to-End Encryption (E2EE)** | Device → Recipient only | Only sender and final recipient |

---

### Digital Certificates & Certificate Authorities

| Term | Definition |
|------|-----------|
| **Certificate Authority (CA)** | A trusted entity that issues digital certificates after validating the identity of applicants. |
| **X.509 Digital Certificate** | A digital document verifying a certificate holder's identity, binding them to a public key, validated by a CA's digital signature. |
| **Chain of Trust** | Root CA → Intermediate CA → End-Entity Certificate |

---

## PGP Encryption & Key Exchange Workflow

**Pretty Good Privacy (PGP)** uses asymmetric encryption for key exchange and symmetric encryption for bulk message encryption.

```
Step 1: Generate key pair
  gpg --gen-key

Step 2: Export public key (share with others)
  gpg --armor --export your@email.com > publickey.asc

Step 3: Import a contact's public key
  gpg --import theirkey.asc

Step 4: Encrypt a message to a contact
  gpg --encrypt --armor --recipient their@email.com message.txt
  → Produces: message.txt.asc

Step 5: Decrypt a received message
  gpg --decrypt message.txt.asc
```

---

## External References

1. [Burp Suite Documentation](https://portswigger.net/burp/documentation) — Official PortSwigger Burp Suite reference
2. [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
3. [GnuPG (GPG) Documentation](https://gnupg.org/documentation/) — PGP encryption implementation reference

---

*← Back to [README](../README.md) · Next: [Real-Time Sharing](03-real-time-sharing.md) →*
