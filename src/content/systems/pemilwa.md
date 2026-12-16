---
id: "sys-pemilwa"
title: "UNY High-Concurrency Student E-Voting Platform"
slug: "pemilwa-evoting"
institution_logo: "/logos/uny.svg"
summary: "Official university-wide student election platform engineered to replace physical paper ballots, scaling from 39,725 voters (8 faculties, 2025) to 43,169 eligible voters across 11 faculties in 2026 (v2) with zero downtime across 6 consecutive annual election cycles (2020–2026)."
excerpt: "To eliminate the logistical delays and recount disputes of physical ballot boxes, I engineered a high-concurrency digital election platform using lightweight Native PHP and direct PostgreSQL transactions. Upgraded to v2 in 2026 (PHP 8.4, Debian 13, Nginx 1.26, Bootstrap 5.3, normalized 5-tier relational routing), the unified single-page voting booth served 43,169 eligible voters across 11 faculties with zero downtime across 6 consecutive annual election cycles."
role: "Lead Systems Architect & Developer"
period:
  start: "2020"
  end: "present"
tech_stack:
  - "PHP 8.4 (Native)"
  - "PostgreSQL"
  - "CAS SSO (phpCAS 1.6)"
  - "Nginx 1.26"
  - "Bootstrap 5.3"
  - "Debian 13"
metrics:
  - label: "Service Availability"
    value: "Zero downtime across 6 consecutive annual election cycles (2020–2026, campus-hosted)"
    provenance: "election-telemetry:2020-2026"
  - label: "Electorate Scale (2026 v2)"
    value: "43,169 eligible voters across 11 faculties + Universitas (up from 39,725 across 8 faculties in 2025)"
    provenance: "election-telemetry:2026-dpt-records"
  - label: "Ballot Architecture (2026 v2)"
    value: "5-Tier relational routing across 58 active ballots and 116 candidate/Kotak Kosong options"
    provenance: "ballot-architecture:v2-2026"
  - label: "Governance & Security"
    value: "Dual-key KPU & BAWASLU bcrypt unlock with 2-tier Universitas/BEM lock + PostgreSQL audit triggers"
    provenance: "tabulation-module:v2-2026"
live_url: "https://pemilwa.uny.ac.id"
archive_status: "live"
architecture_type: "native"
database:
  local_development: "PostgreSQL / MySQL Parity"
  production_cluster: "PostgreSQL 15+ (UNY Central Infrastructure)"
  concurrency_mechanism: "Multi-ballot submission with ACID-compliant row locking"
security_profile:
  auth_provider: "Institutional Central Authentication Service (CAS) Single Sign-On over TLS"
  network_perimeter: "Campus on-premise university data center with automated time-window guards"
  audit_logging: "Cryptographic session audit trail with immutable single-use state transitions"
provenance_source: "career-archive.md:52-56; pemilwa-architecture-spec"
privacy_level: "public"
epistemic_status: "verified-fact"
verification_notes: "Production PostgreSQL cluster on Debian 13 + Nginx 1.26 + PHP 8.4-FPM at UNY central data center. Upgraded from v1 (2020–2025, 39,725 voters) to v2 (2026, 43,169 voters across 11 faculties) with normalized relational 5-tier routing, bcrypt dual-key locks, and security hardening."
evidence:
  - type: "live"
    label: "Live System"
    url: "https://pemilwa.uny.ac.id"
    is_internal: false
    status: "available"
  - type: "internal-pdf"
    label: "Architectural Dossier (PDF)"
    url: "/docs/systems/01-pemilwa-concurrency-dossier.pdf"
    is_internal: true
    status: "available"
  - type: "repository"
    label: "Sanitized Architecture Spec"
    url: "https://github.com/mauliv/pemilwa-architecture"
    is_internal: false
    status: "needs-confirmation"
---

## 1. Context & Operational Mandate

UNY's student elections originally relied on physical ballot boxes across multiple campus locations, creating logistical delays, recount disputes, and zero real-time visibility. Over six consecutive annual cycles (2020 to 2026), the platform scaled from 39,725 eligible students across 8 faculties (v1, 2020–2025) to **43,169 eligible students across 11 faculties + Universitas** in the **2026 v2 production release** (`58` active ballots, `116` candidate and *Kotak Kosong* options, `9,416` voters / `21.81%` turnout / `23,564` recorded ballots in 2026).

As Lead Systems Architect & Developer, I designed and built the **Pemilwa E-Voting Platform** (`pemilwa.uny.ac.id`) from the ground up and led the 2026 v2 modernization on **Debian 13 + Nginx 1.26.3 + PHP 8.4.28-FPM + PostgreSQL**, replacing physical voting with a verified, tamper-evident digital election system.

Student elections carry intense political scrutiny, competing student coalitions, and a strict single-day voting timeframe. Any system outage, vote loss, or database issue can cause immediate public dispute. In this high-stakes environment, **consistent uptime, vote integrity, and system reliability are the top priorities**.

![Pemilwa UNY 2026 Landing Page](/images/pemilwa/2026_01_landing_page.png)

---

## 2. Peak Election Traffic & 2026 Scale

Election day creates sharp, concentrated traffic bursts on campus university infrastructure:
- **43,169 Eligible Student Voters (2026 DPT)** distributed across 11 faculties, vocational campuses, and over a hundred study programs (up +8.67% from 39,725 voters across 8 faculties in 2025).
- **Traffic Spikes:** Activity peaks heavily in the morning when polls open and during the final hour before polls close.
- **On-Premise Infrastructure:** Hosted on campus servers in the university data center (upgraded in 2026 from legacy FreeBSD 12 / PHP 7.3 to hardened Debian 13 / PHP 8.4-FPM), where keeping server resource usage lightweight and predictable is essential to prevent slowdowns.

To withstand these surges without crashing, I kept the application architecture clean, lightweight, and directly connected to the database to ensure fast response times even when thousands of students access the site simultaneously.

---

## 3. Engineering Strategy: Clean Native PHP 8.4 & Multi-Layer Caching

To ensure high availability and responsiveness under heavy load, I built and modernized the platform with **clean, lightweight Native PHP (PHP 8.4 in 2026)**:

1. **Low Memory Footprint:** Direct, modular Native PHP without heavy MVC framework abstractions keeps memory usage per worker under 8MB, executing core transactions in milliseconds.
2. **OPcache & Persistent Connections:** Frozen PHP OPcache timestamps on election day serve pre-compiled bytecode directly from RAM, paired with persistent PostgreSQL connections and batched booth queries (eliminating N+1 queries and legacy per-request overhead).
3. **2026 Pre-Booth Photo Prefetching & WebP Pipeline:** While a voter verifies identity before entering the booth, the server resolves only that student's 5 eligible ballot portrait URLs, emits `<link rel="prefetch">` hints, and warms resized `216x288` WebP portraits (`104` files totaling `~0.58 MB`) so the ballot booth renders immediately on congested campus Wi-Fi.
4. **Atomic File Caching & Indexing:** 12-hour atomic JSON caches (`LOCK_EX` + temp-file rename) serve static ballot catalogs and schema metadata, a 15-second single-pass cache absorbs live faculty turnout polling, and 9 B-tree indexes optimize DPT and ballot aggregation.
5. **Direct Transactional Checks:** Vote validation and eligibility checks execute inside database transactions using ACID-compliant PostgreSQL row locking and unique per-ballot constraints so concurrent requests are processed sequentially and safely.

---

## 4. The 5-Tier Ballot Routing Architecture

An institutional university election comprises multiple concurrent elections across different levels of student governance. When an eligible student enters the voting booth, they receive up to **5 separate ballot papers** corresponding to their faculty and department:

| Bilik | Scope | Level | Description |
| :---: | :--- | :--- | :--- |
| **1** | **University Student Senate (DPM UNY)** | University Legislative | **Faculty Constituency:** Students elect legislative representatives for their respective faculty. |
| **2** | **Student Government Executive (BEM UNY)** | University Executive | **Campus-Wide Presidential Ticket:** Universal presidential & vice-presidential candidates for all 43,169 students (2026). |
| **3** | **Faculty Student Council (DPM Fakultas)** | Faculty Legislative | Faculty-level student legislative council. |
| **4** | **Faculty Student Board (BEM Fakultas)** | Faculty Executive | Faculty-level student executive leadership. |
| **5** | **Department Student Association (HIMA)** | Department Association | Academic study program student association (*Himpunan Mahasiswa*). |

### Authoritative Relational Mapping (Upgraded in v2 / 2026)
To ensure every student receives the exact ballots they are eligible for:
- In v2 (2026), I replaced legacy string-slicing and hardcoded campus exceptions with a normalized relational routing schema mapping each academic program deterministically to its faculty, legislative electoral district (*dapil*), and department association (`HIMA`, including cross-program shared associations).
- This architecture handles 2-digit faculty codes (such as Medicine, Psychology, and Law) and multi-campus regional programs cleanly without manual code branches.
- Empty tiers automatically display *"Tidak ada calon terdaftar (Kosong)"*, while single-candidate **BEM** and **HIMA** contests automatically pair with **Kotak Kosong** (and single-candidate **DPM** races remain valid solo ballots).

---

## 5. Unified Single-Page Ballot Experience

I designed the voting booth as a responsive Bootstrap 5.3 single-page ballot layout (with a 3-step voter progress bar in 2026) where all 5 elections are presented together on one screen:

1. **Single-Transaction Vote Submission:** Voters cast their choices across all active ballots in a single confirmation. A database transaction with ACID-compliant row locking records the votes, marks the student as having voted, and locks their session permanently, eliminating partial or incomplete submissions.
2. **Parity with Physical Polling:** If a student closes their browser before submitting, their status remains unvoted, allowing them to re-authenticate via CAS SSO and complete their vote. Once submitted, their account is permanently locked.
3. **Pre-Booth Warning & Exit Guard:** Combines a prominent pre-booth refresh/tab alert with browser `beforeunload` exit listeners and single-submit button locking.
4. **Shared-Device 10-Second Auto-Logout (2026):** After vote confirmation, the completion screen counts down 10 seconds and automatically logs out both the local PHP session and UNY CAS SSO so consecutive voters on shared campus stations never inherit a prior session.
5. **Clear Handling of Uncontested Races:** Study programs with uncontested elections (*aklamasi*), single-candidate *Kotak Kosong* pairings, or empty tiers display informative notices rather than error alerts.

---

## 6. Security Hardening, Perimeter Controls & Auditability

- **Centralized Authentication (CAS SSO):** Upgraded in 2026 to Composer `apereo/phpcas` (`1.6.2`) over TLS with enforced server CA validation (`CAS_SERVER_CA_CERT`) and strict localhost-only dev mocking so institutional credentials never touch the application environment.
- **Session, CSRF & Security Headers:** Cryptographic `random_bytes(16)` session tokens bound to server sessions via `hash_equals()`, CSRF verification on all mutating POST forms, `HttpOnly` + `SameSite=Lax` + `Secure` cookies, CSP (`frame-ancestors 'none'`), `X-Frame-Options: DENY`, `nosniff`, `Cache-Control: no-store`, and IP-based brute-force rate limiting.
- **Automated Cutoff & Staging Gates:** Server-side WIB time-window guards enforce election hours, paired with an optional pre-launch staging gate for controlled public beta testing and a JSON healthcheck endpoint.
- **Dual-Stage Telemetry, PII Minimization & DB Triggers:** Records both token-issuance and vote-submission telemetry (with client device hints for admin anomaly checks), dropped unused phone numbers from the 2026 voter table, enforces fail-closed admin access with audit logging, and uses PostgreSQL triggers to record row-level database DML history.

---

## 7. Dual-Key Governance, 2-Tier BEM Lock & Real-Time Telemetry

To ensure transparency and public trust while safeguarding official results until scheduled tallying, I engineered specialized telemetry and governance modules:

### Dual-Key "Digital Ballot Box Unlocking" & 2-Tier Universitas Lock (2026)
To replicate the physical election procedure where ballot boxes remain locked until the official vote-counting plenary:
- Candidate vote counts remain sealed after polls close, protected in v2 by **`bcrypt`-hashed** dual keys (`password_verify()`) and 5-attempt lockout throttling.
- The **Election Commission (KPU)** and the **Election Oversight Board (BAWASLU)** each hold separate, independent authorization passwords, requiring both keys simultaneously to unlock each faculty box (`12 / 12` boxes in 2026).
- **2-Tier Universitas / BEM Universitas Lock (2026):** Added a second independent lock tier specifically for **BEM Universitas** so unlocking Universitas first reveals DPM Universitas results while keeping the presidential race sealed until the plenary climax.

![Ballot Box Index 2026](/images/pemilwa/2026_03_rekap_index.png)

### Faculty Turnout Telemetry
Visualizes live voter turnout percentages across all 11 faculties in official university sequence (with a 15-second atomic cache in 2026), updating election commissioners and observers without disclosing candidate vote tallies:

![Real-time Faculty Turnout 2026](/images/pemilwa/2026_02_live_count_fakultas.png)

### Candidate Results Dashboard
Once unlocked by KPU and BAWASLU, the dashboard tabulates official votes, displaying candidate cards, *Kotak Kosong* pairings, vote tallies, participation stats, and comparative progress bars in a responsive Bootstrap 5.3 interface:

![Election Results Dashboard 2026](/images/pemilwa/2026_04_rekap_hasil.png)

---

## 8. Empirical Outcomes

Context: each election runs as a single-day window on campus-hosted infrastructure with ample local bandwidth.

- **100% Service Availability:** Zero downtime and zero lost votes across **6 consecutive annual election cycles (2020–2026)**.
- **43,169 Eligible Voters in 2026 (up from 39,725 in 2025):** Processed `58` active ballots across `11` faculties + Universitas (`9,416` voters / `21.81%` turnout / `23,564` total recorded votes in 2026) with fast response times during peak surges.
- **Zero Inconsistent Ballots:** The unified single-page submission prevents partial selections and duplicate vote attempts; no inconsistent ballots were recorded.
- **Institutional Trust:** Recognized by university leadership, UPT TIK, faculty deans, and student election commissions as the authoritative e-voting platform for Universitas Negeri Yogyakarta.
