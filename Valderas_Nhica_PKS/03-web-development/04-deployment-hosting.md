# 04 · Deployment, Hosting & Cloud / Virtualization Fundamentals

> **Module path:** `03-web-development/04-deployment-hosting.md`

---

## Table of Contents

1. [Web Deployment Overview](#web-deployment-overview)
2. [Environment Variables & Configuration](#environment-variables--configuration)
3. [Module 5 — Cloud & Virtualization Fundamentals](#module-5--cloud--virtualization-fundamentals)
4. [External References](#external-references)

---

## Web Deployment Overview

| Platform | Type | Best For |
|----------|------|---------|
| **Vercel** | PaaS | Next.js apps; serverless edge functions |
| **Netlify** | PaaS | Static sites; form handling; edge functions |
| **Railway** | PaaS | Fullstack apps with databases |
| **Render** | PaaS | APIs, databases, background workers |
| **AWS / GCP / Azure** | IaaS | Enterprise-scale, custom infrastructure |

### Typical Next.js Deployment Flow

```
Local Dev ──► GitHub Push ──► Vercel CI/CD Pipeline
                                     │
                         ┌───────────▼──────────┐
                         │  Build (next build)   │
                         │  Lint & Type Check    │
                         │  Deploy to Edge CDN   │
                         └───────────────────────┘
                                     │
                         Production URL served globally
```

---

## Environment Variables & Configuration

```bash
# .env.local (Never commit to Git!)
NEXT_PUBLIC_SUPABASE_URL=https://xyzcompany.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...
DATABASE_URL=postgresql://user:password@host:5432/dbname
API_SECRET_KEY=your-super-secret-key
```

```javascript
// Accessing in Next.js
const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL;  // Client-side
const secretKey   = process.env.API_SECRET_KEY;             // Server-side only
```

> **Security Rule:** Variables prefixed with `NEXT_PUBLIC_` are exposed to the browser. Never prefix sensitive secrets with `NEXT_PUBLIC_`.

---

## Module 5 — Cloud & Virtualization Fundamentals

### Key Definitions

| Term | Definition |
|------|-----------|
| **Hypervisor** | Software, firmware, or hardware that creates and runs virtual machines by abstracting physical hardware. |
| **Type 1 Hypervisor (Bare-metal)** | Runs **directly on host hardware** to manage operating systems (e.g., VMware ESXi, Microsoft Hyper-V, Xen). |
| **Type 2 Hypervisor (Hosted)** | Runs **on top of an existing host OS** (e.g., VirtualBox, VMware Workstation, Parallels). |
| **Cloud Storage** | Applications providing cloud-based server space for file storage, accessibility, and synchronization across devices using a single account. |
| **CDN** | A distributed network of servers worldwide that caches content closer to users to minimize latency and download times. |
| **CASB** | *Cloud Access Security Broker* — security software deployed between network consumers and cloud providers to enforce security policies, SSO, access controls, and malware scanning. |

---

### Hypervisor Comparison

```
TYPE 1 — BARE-METAL HYPERVISOR
┌────────────────────────────────┐
│          Hardware              │
├────────────────────────────────┤
│      Type 1 Hypervisor         │  ← Runs directly on hardware
├──────────┬──────────┬──────────┤
│  VM 1    │  VM 2   │  VM 3   │
│  (OS A)  │  (OS B) │  (OS C) │
└──────────┴──────────┴──────────┘
Examples: VMware ESXi, Hyper-V, Xen, KVM

TYPE 2 — HOSTED HYPERVISOR
┌────────────────────────────────┐
│          Hardware              │
├────────────────────────────────┤
│       Host Operating System    │
├────────────────────────────────┤
│      Type 2 Hypervisor         │  ← Runs on top of host OS
├──────────┬─────────────────────┤
│  VM 1    │      VM 2          │
│  (OS A)  │      (OS B)        │
└──────────┴─────────────────────┘
Examples: VirtualBox, VMware Workstation, Parallels Desktop
```

---

### Cloud Deployment Models

| Model | Description | Example |
|-------|-------------|---------|
| **Public Cloud** | Resources provided by third-party providers over the public internet | AWS, Google Cloud, Azure |
| **Private Cloud** | Infrastructure operated solely for a single organization | On-premises OpenStack |
| **Hybrid Cloud** | Combination of private and public cloud with data-sharing rules | Hospital internal + AWS |
| **Community Cloud** | Resources/costs shared among organizations with common needs | Government agencies |

```
CLOUD DEPLOYMENT SPECTRUM

Private ◄──────────────────────────────────────────► Public
  │                                                     │
  │  Maximum control                 Maximum scalability │
  │  Maximum security                Minimum management  │
  │  Highest cost                    Lowest entry cost   │
  │                                                     │
  └──────────── Hybrid / Community Cloud ───────────────┘
```

---

### Cloud Service Models

```
┌─────────────────────────────────────────────────────────┐
│                    CLOUD SERVICES                        │
├──────────────────────────────────────────────────────────┤
│  IaaS (Infrastructure)  │  PaaS (Platform)  │  SaaS    │
│  You manage:            │  You manage:       │  Provider│
│  • OS                   │  • Application     │  manages │
│  • Runtime              │  • Data            │  everything│
│  • Data                 │                   │          │
│  • Application          │  Provider manages: │          │
│                         │  • OS, Runtime,    │          │
│  Provider manages:      │    Infrastructure  │          │
│  • Hardware only        │                   │          │
│  Example: AWS EC2       │  Example: Vercel   │  Gmail   │
└─────────────────────────────────────────────────────────┘
```

---

### Content Delivery Network (CDN)

```
Without CDN:
User (Philippines) ──────────────────────► Origin Server (USA)
                         High latency (~200ms)

With CDN:
User (Philippines) ──► CDN Edge Node (Singapore) ──► Cached Content
                         Low latency (~20ms)
                    (Only fetches from origin on cache miss)
```

**CDN Benefits:**
- Reduced latency via geographic proximity
- DDoS attack absorption at edge
- Reduced origin server load
- Static asset caching (images, CSS, JS)

---

### Cloud Access Security Broker (CASB)

```
Employees / Devices
       │
       ▼
┌─────────────┐
│    CASB     │ ← Enforces: SSO, Access Controls,
│  (Security  │             DLP, Malware Scanning,
│   Broker)   │             Compliance Policies
└──────┬──────┘
       │
       ▼
Cloud Services (AWS, Google Workspace, Salesforce, etc.)
```

---

## External References

1. [Next.js Deployment Documentation](https://nextjs.org/docs/app/building-your-application/deploying) — Official Vercel/Next.js deployment guide
2. [AWS Cloud Computing Concepts](https://aws.amazon.com/what-is-cloud-computing/) — Cloud fundamentals from Amazon
3. [NIST Cloud Computing Definition](https://csrc.nist.gov/publications/detail/sp/800-145/final) — Authoritative cloud taxonomy (NIST SP 800-145)

---

*← Back to [README](../README.md) · Next: [Programming Fundamentals](../01-programming-fundamentals/) →*
