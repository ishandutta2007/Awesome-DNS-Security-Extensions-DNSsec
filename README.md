# Awesome-DNS-Security-Extensions-DNSsec

## Top DNS Security Extensions (DNSSEC) Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on DNSSEC Zone Signing, Cryptographic Key Rollover (KSK/ZSK), DNSSEC-Validating Resolvers, DANE/TLSA & DNS-over-HTTPS/TLS*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **DNS Security Extensions (DNSSEC)**. These tools protect domain name resolution against cache poisoning, DNS spoofing, and man-in-the-middle (MitM) hijacking by signing DNS zones with asymmetric cryptography (`RRSIG`, `DNSKEY`, `DS`, `NSEC`/`NSEC3`), automating Key Signing Key (KSK) and Zone Signing Key (ZSK) rollovers, validating signatures at recursive resolvers, and enabling DANE (`TLSA`) certificate pinning.



**Examples** include Cloudflare DNSSEC, Amazon Route 53, NS1 (IBM), Google Cloud DNS, Azure DNS, DNSimple, EasyDNS, Verisign, Akamai Edge DNS, and PowerDNS (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, automated DNSSEC-signing authoritative name servers (PowerDNS, Knot DNS, NSD, BIND 9, CoreDNS), high-speed validating recursive resolvers (Unbound, Knot Resolver), automated key rollover engines (OpenDNSSEC), and DNSSEC chain-of-trust diagnostic tools — ideal for DNS administrators, network engineers, SecOps teams, and infrastructure architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Azure DNS](https://microsoft.com)** | Cloud-native authoritative DNS hosting service supporting standards-compliant DNSSEC zone signing, automated key management, and seamless Azure Resource Manager integration. | $0.50/zone/mo (first 25 zones; $0.10/zone thereafter) + $0.40/million queries (first 1B/mo) | No always-free tier; $200 free trial credit valid for 30 days for new Azure accounts | $331.8B (Microsoft FY2026; Azure >$100B) |
| **[Amazon Route 53](https://amazon.com)** | Highly available cloud DNS web service supporting DNSSEC signing for public hosted zones backed by AWS KMS Customer Managed Keys (CMKs) and DNSSEC validation for Route 53 Resolver. | $0.50/hosted zone/mo + $0.40/million standard queries | No permanent free tier; hosted zones deleted within 12 hours of creation are not billed, plus free Alias queries to AWS resources (ELB, CloudFront, S3) | $128.73B (AWS FY2025; >$184B Q3 2026 run-rate) |
| **[IBM NS1 Connect (formerly NS1)](https://ibm.com)** | Enterprise managed DNS and traffic steering platform featuring automated DNSSEC key management, API-driven DS record updates, and Pulsar intelligent routing. | $99–$108/mo (Essentials Plan) | Forever-free Developer Account (5M queries/mo, 500 DNS records, 1 filter chain, 1 monitor) + 30-day full-access free trial | $67.54B (IBM FY2025; $69.87B TTM Q3 2026) |
| **[Google Cloud DNS](https://google.com)** | Scalable, resilient Anycast DNS service providing managed DNSSEC signing with customizable algorithms (ECDSAP256SHA256, RSASHA256), NSEC3 denial-of-existence, and automatic key rotation. | $0.20–$0.40/zone/mo + $0.40/million standard queries (first 1B/mo) | No always-free tier; $300 free trial credit valid for 90 days for new Google Cloud accounts | $58.71B (Google Cloud FY2025; $30.71B Q3 2026) |
| **[Akamai Edge DNS](https://akamai.com)** | Cloud-based Anycast authoritative DNS service providing automated DNSSEC signing, high-volume query absorption, and inline DDoS mitigation. | Enterprise annual contracts (typically starting ~$1,000+/mo via sales) | No permanent free tier; no self-serve trial (sales-led PoC evaluations only) | $4.21B (Akamai FY2025; $4.45B FY2026E) |
| **[Cloudflare DNS & One-Click DNSSEC](https://cloudflare.com)** | Global Anycast authoritative DNS platform offering one-click DNSSEC activation, automatic ECDSA P-256 zone signing, automated key rotation, and DS record provisioning for Cloudflare Registrar domains. | $20–$25/mo per zone (Pro Plan) | Forever-free tier: $0/mo, unlimited queries, unmetered DDoS mitigation, DNSSEC included, up to 200 DNS records/zone, 8-day analytics | $2.17B (Cloudflare FY2025; $2.99B FY2026E) |
| **[Verisign Managed DNS & Registry DNSSEC](https://verisign.com)** | Global internet infrastructure operator managing `.com` and `.net` root/TLD DNSSEC infrastructure alongside enterprise authoritative DNSSEC hosting. | $10.97/yr wholesale `.com` registry fee (effective Nov 2026; retail managed DNS sold to Neustar in 2018) | No retail free tier or trial (operates critical TLD registry infrastructure for registrars) | $1.66B (Verisign FY2025; $1.76B FY2026E) |
| **[PowerDNS (Open-Xchange Enterprise Support & Cloud)](https://powerdns.com)** | Commercial enterprise distribution and support for the PowerDNS authoritative server, recursor, and dnsdist load balancer with automated live-signing DNSSEC pipelines. | $0 core open-source; ~$10+/mo on managed marketplaces (e.g., Elestio) or annual Open-Xchange enterprise support contracts | Forever-free GPLv2 open-source self-hosting; live demos/PoCs on request; credit-based trials on third-party marketplaces | ~$56M (€51.8M Open-Xchange parent annual revenue) |
| **[easyDNS](https://easydns.com)** | Managed authoritative DNS provider supporting automated DNSSEC zone signing, key rollovers, secondary DNS synchronization, and Anycast DDoS resilience. | $20/yr (DNS Standard; 1M queries/mo, 3 Anycast clouds); $40/yr (Pro); $149.50/yr (Enterprise) | No permanent free tier; 30-day free trial across Standard, Pro, and Enterprise plans | Private/Bootstrapped (~300k domains, ~100k paid customers) |
| **[DNSimple](https://dnsimple.com)** | Developer-friendly DNS hosting and domain registrar platform offering one-click DNSSEC setup, automatic DS record synchronization, and a rich REST API for automated certificate/DANE workflows. | $0/mo base + $0.50/hosted zone/mo (Solo); $19/mo (Solo Pro); $29/mo (Teams) | Solo tier has $0 base fee (50k queries/mo included, $0.50/zone/mo); 30-day free trial on Solo Pro and Teams | ~$3M est. ARR (Private/Bootstrapped) |



## Open-Source GitHub Projects



- **[PowerDNS Authoritative Server (`PowerDNS/pdns`)](https://github.com)**  

  Flagship open-source authoritative DNS server supporting live on-the-fly DNSSEC signing, Front-Signing (pre-signed zones), automated KSK/ZSK management via `pdnsutil`, and SQL/LMDB backends.



- **[Knot DNS](https://nic.cz)**  

  High-performance, authoritative-only open-source DNS server developed by CZ.NIC featuring fully automated DNSSEC signing, zero-downtime key rollovers, NSEC3, and PKCS#11 HSM support.



- **[NLnet Labs NSD (Name Server Daemon)](https://github.com)**  

  Ultra-fast, lightweight, security-focused authoritative-only open-source DNS server trusted by root and TLD operators for serving DNSSEC-signed zones with minimal memory footprint.



- **[NLnet Labs Unbound](https://github.com)**  

  Industry-standard validating, recursive, and caching open-source DNS resolver implementing strict DNSSEC chain-of-trust validation, QNAME minimization, and DNS-over-TLS/HTTPS.



- **[BIND 9 (ISC)](https://isc.org)**  

  Pioneering open-source DNS suite providing both authoritative and recursive DNSSEC capabilities, including `dnssec-policy` for completely automated key generation and rollovers.



- **[CoreDNS](https://github.com)**  

  CNCF graduated open-source, cloud-native DNS server written in Go featuring a flexible plugin architecture (`dnssec`, `sign`, `forward`) for Kubernetes and dynamic service discovery.



- **[Knot Resolver](https://nic.cz)**  

  Scalable, modular open-source caching full resolver with full DNSSEC validation, LuaJIT policy scripting, and DNS-over-HTTPS/TLS support.



- **[OpenDNSSEC](https://github.com)**  

  Dedicated open-source turnkey DNSSEC signing engine acting as a bump-in-the-wire signer that automates key lifecycle management, HSM integration (PKCS#11), and zone signing.



- **[NLnet Labs `ldns` & `drill`](https://github.com)**  

  Foundational open-source C library and `drill` diagnostic CLI engineered specifically for DNSSEC debugging, tracing chains of trust (`drill -TD`), and signing zone files (`ldns-signzone`).



- **[dnsdist (PowerDNS)](https://github.com)**  

  Highly programmable, DNS-aware open-source load balancer protecting DNSSEC authoritative servers and resolvers with DoH/DoT termination, Lua packet filtering, and DDoS mitigation.



- **[AdGuard Home](https://github.com)**  

  Popular self-hosted open-source network-wide DNS server and recursive proxy supporting upstream and local DNSSEC validation, DNS-over-HTTPS, and DNS-over-QUIC.



- **[Pi-hole (with Unbound DNSSEC)](https://github.com)**  

  Widely deployed self-hosted DNS sinkhole and local caching resolver featuring built-in DNSSEC validation flags and native integration with Unbound as a local validating recursor.



- **[Technitium DNS Server](https://github.com)**  

  Full-featured, cross-platform open-source authoritative and recursive DNS server written in C#/.NET with an intuitive web GUI, one-click DNSSEC zone signing, and automated key rollovers.



- **[Blocky](https://github.com)**  

  Fast, lightweight open-source DNS proxy and ad-blocker written in Go supporting DNSSEC-validating upstream resolvers, DoH/DoT, and Prometheus metrics.



- **[dnscrypt-proxy](https://github.com)**  

  Flexible open-source DNS proxy supporting encrypted DNS protocols (DNSCrypt, DoH, Oblivious DoH) and enforcement of DNSSEC-validating upstream servers.



- **[Hickory DNS (formerly Trust-DNS)](https://github.com)**  

  Memory-safe, modern open-source DNS client, recursive resolver, and authoritative server written in Rust featuring native DNSSEC cryptographic validation and signing.



- **[miekg/dns (Go DNS Library)](https://github.com)**  

  De-facto standard open-source DNS library in Go implementing complete wire-format parsing, `RRSIG`/`DNSKEY`/`DS`/`NSEC3` record creation, and cryptographic signing for custom DNS tools.



- **[dnspython](https://github.com)**  

  Comprehensive open-source DNS toolkit for Python supporting full DNSSEC signature validation, zone transfers (`AXFR`/`IXFR`), dynamic updates, and DoH/DoT queries.



- **[DNSViz](https://github.com)**  

  Open-source tool and visualization suite for analyzing and auditing the authentication chain of a DNSSEC-signed domain name, pinpointing broken `DS` delegations and expired signatures.



- **[Zonemaster](https://github.com)**  

  Joint open-source DNS testing framework developed by AFNIC and The Swedish Internet Foundation performing deep health, delegation, and DNSSEC validation audits.



### Additional Strong Open-Source Options



- **[OctoDNS (GitHub)](https://github.com)** — Open-source "DNS as Code" tool enabling teams to manage DNS zones, records, and DNSSEC configurations declaratively across multiple providers in Git.

- **[DNSControl (Stack Exchange)](https://github.com)** — Opinionated open-source Domain Specific Language (DSL) and CLI for version-controlling and deploying DNS records and DNSSEC toggles across providers.

- **[SoftHSMv2](https://github.com)** — Open-source software PKCS#11 Hardware Security Module (HSM) used with Knot DNS, PowerDNS, and OpenDNSSEC to protect DNSSEC private signing keys.
