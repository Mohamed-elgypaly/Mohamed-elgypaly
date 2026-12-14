# Mohamed Elgypaly

**Application Security Researcher • Independent Security Consultant • Software & Tooling Engineer**

> **Availability:** Open for **Freelance Security Assessments**, **AppSec Code & CI/CD Hardening**, **Custom Engineering Projects**, and **Security / Software Internships** (`Remote Worldwide • Giza, Egypt • EN / AR`).

I audit web applications, APIs, authentication flows, and network infrastructure for server-side logic and authorization flaws — and build clean, CI-tested software and security tooling in **Python**, **TypeScript**, **Go**, **Swift**, and **Bash**.

- **Live Portfolio & Service Packages:** [mohamed-elgypaly.github.io](https://mohamed-elgypaly.github.io/)
- **Hire / Project Inquiries:** [elgypalymohamed@gmail.com](mailto:elgypalymohamed@gmail.com?subject=Security%20Audit%20%2F%20Engineering%20Inquiry)
- **LinkedIn:** [linkedin.com/in/mohamed-elgypaly-47226637b](https://www.linkedin.com/in/mohamed-elgypaly-47226637b/)
- **HackerOne:** [@mohamed-101](https://hackerone.com/mohamed-101) *(Verified Researcher — Milestone Level 1)*

---

### Freelance & Consulting Services

| Service | Scope & Focus | Client Deliverables |
|---|---|---|
| **1. Web, API & Auth Security Audit** | OWASP Web & API Top 10, BOLA/IDOR/BFLA, OAuth2/JWT revocation, step-up auth, REST/GraphQL/WebSocket logic, edge/WAF exposure | Reproducible PoC report, severity triage, code-level remediation guidance, and patch verification retest |
| **2. Security Code Review & CI Hardening** | White-box review for `FastAPI`, `Express`/`Fastify`, `Go`, and `Firebase` rules; GitHub Actions supply-chain SHA pinning, `CodeQL`, and secret scanning | PR-ready security fixes, automated regression tests (`Pytest` / `Vitest` / `Go test`), and hardened CI workflows |
| **3. Custom Tooling, Backend & macOS Apps** | Reconnaissance & Nmap/OSINT automation CLIs, secure REST APIs & full-stack portals, native `Swift / SwiftUI / AppKit` macOS utilities | Tested source code, green GitHub Actions CI, Docker/DMG packaging, and technical documentation |

---

### Selected Security Research & Upstream Contributions

- **Telecom Core Network (`GSMA IR.21` / `SS7` & `Diameter`) Exposure:** Responsibly disclosed exposed roaming and core-network infrastructure documentation; formally acknowledged and remediated by the telecom operator's Threat Intelligence team.
- **OAuth2 & WebSocket Step-Up Authentication Bypass:** Identified session-state desynchronization across REST and WebSocket endpoints allowing unrevoked bearer tokens to bypass step-up verification boundaries.
- **Edge `F5 ASM WAF` Routing & Cloud Access Control:** Reported HTTP Host-header routing differentials, unauthenticated gateway abuse paths, and exposed cloud database configurations.
- **Upstream Open-Source Security (`Primex-tech-labs/codepilot`):** Merged Fernet OAuth token-at-rest encryption and open-redirect regression test suites ([PR #71](https://github.com/Primex-tech-labs/codepilot/pull/71)) into `main`, plus GitHub Actions supply-chain commit-SHA pinning ([PR #86](https://github.com/Primex-tech-labs/codepilot/pull/86)).

---

### Featured Repositories (100% CI Verified)

- **[safeeyes-macos](https://github.com/Mohamed-elgypaly/safeeyes-macos)** (`Swift / SwiftUI / AppKit`) — Zero-dependency native macOS sister port of [SafeEyes](https://github.com/slgobinath/safeeyes) (`v1.0.0` signed-ready DMG release, multi-monitor fullscreen break shields, Strict Mode, English + Arabic RTL, `32/32` XCTests, macOS CI + CodeQL).
- **[oran-handover-guard](https://github.com/Mohamed-elgypaly/oran-handover-guard)** (`Python / 4G-5G-O-RAN Security`) — Physics-informed (`Timing Advance` path-loss bound, `dRSRP/dt` gradient, spatial neighbor correlation) & `RRC/NAS` protocol-state detector for Fake Base Stations (`StingRay`), `Event A3` `PCI`-overshadowing handover hijacks, and `2G` bidding-down attacks, paired with an open Arabic cellular-security reference book (`Pytest CI`).
- **[auto-nmap-scanner](https://github.com/Mohamed-elgypaly/auto-nmap-scanner)** (`Bash / Nmap`) — Two-stage host-discovery and service-enumeration CLI hardened against option injection, with `--pn` fallback and ShellCheck CI.
- **[E-Tech](https://github.com/Mohamed-elgypaly/E-Tech)** & **[FreshCart](https://github.com/Mohamed-elgypaly/FreshCart)** (`Python / FastAPI`) — Async e-commerce & inventory backends implementing Argon2id hashing, JWT RBAC, BOLA isolation, RFC `Idempotency-Key` conflict guards, optimistic concurrency, and Pytest CI.
- **[FashionVibe](https://github.com/Mohamed-elgypaly/FashionVibe)** & **[mahfouz-academy](https://github.com/Mohamed-elgypaly/mahfouz-academy)** (`TypeScript / Node.js / Vite`) — Fastify & Express/Firebase applications featuring Zod/Joi validation, fail-closed RBAC guards, privilege-escalation protections, and automated CI suites.
- **Go AppSec Guard Packages:** **[API Security](https://github.com/Mohamed-elgypaly/Web-Security-Mastery-API)** • **[XSS & CSP Nonce](https://github.com/Mohamed-elgypaly/Web-Security-Mastery-XSS)** • **[SQLi Safe Builders](https://github.com/Mohamed-elgypaly/Web-Security-Mastery-SQLi)** (`Go 1.22`) — Standard-library `net/http` defensive middlewares and parameterized query helpers verified with `go vet` and `go test -race`.

---

### Technical Stack & Credentials

- **Application & Network Security:** OWASP Web/API Top 10, Burp Suite, CodeQL, Semgrep, Nmap, Wireshark, FortiGate NGFW/VPN/IPS, Cisco CCNA (NTI & Cisco NetAcad), TryHackMe Top 15%, Mossé Cyber Security Institute (`MCSI`).
- **Languages & Frameworks:** Python (`FastAPI`, `SQLAlchemy`, `Pytest`), TypeScript/JavaScript (`Fastify`, `Express`, `Vite`, `Vitest`), Go (`net/http`), Swift (`SwiftUI`, `AppKit`, `XCTest`), Bash, C/C++, SQL.
