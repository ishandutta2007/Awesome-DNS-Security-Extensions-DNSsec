<p align="center">
  <img src="assets/banner.svg" alt="Awesome DNS Security Extensions (DNSSEC) Ecosystem Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-DNS-Security-Extensions-DNSsec/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-DNS-Security-Extensions-DNSsec?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome DNS Security Extensions (DNSSEC)

## 🛡️ Top DNSSEC Zone Signing, Key Rollover, Validating Resolvers & DANE Ecosystem

**Curated List of SaaS/Commercial DNSSEC Platforms & Open-Source GitHub Projects**  
*Focused on DNSSEC Zone Signing, Cryptographic Key Rollover (KSK/ZSK), DNSSEC-Validating Resolvers, DANE/TLSA Certificate Pinning & Encrypted DNS (DoH/DoT/DoQ)*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial DNSSEC platforms** and **open-source DNS security projects** for **DNS Security Extensions (DNSSEC)**. These tools protect domain name resolution against cache poisoning, DNS spoofing, and man-in-the-middle (MitM) hijacking by signing DNS zones with asymmetric cryptography (`RRSIG`, `DNSKEY`, `DS`, `NSEC`/`NSEC3`), automating Key Signing Key (KSK) and Zone Signing Key (ZSK) rollovers, validating signatures at recursive resolvers, and enabling DANE (`TLSA`) certificate pinning.

**Ideal for:** DNS administrators, network engineers, SecOps teams, cloud architects, and DevSecOps practitioners looking for authoritative DNSSEC servers, validating resolvers, DNS-as-Code tooling, and chain-of-trust diagnostics.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **DNS Security & Managed DNS Services** market is estimated at **$4.5B–$6.0B+ in 2026** (growing at ~12–15% CAGR), driven by zero-trust adoption, DDoS mitigation, and mandatory DNSSEC/DANE compliance across government and enterprise networks. The commercial market is **moderately concentrated** at the top—dominated by hyperscalers and edge/CDN giants (Microsoft Azure, AWS Route 53, Google Cloud, Cloudflare, Akamai, IBM NS1)—while remaining **healthy and fragmented** in the developer-focused and self-hosted open-source tiers.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Pi-hole (with Unbound DNSSEC)](https://github.com/pi-hole/pi-hole)** [![GitHub_Stars](https://img.shields.io/github/stars/pi-hole/pi-hole?style=social&color=white)](https://github.com/pi-hole/pi-hole/stargazers)  
  Widely deployed self-hosted DNS sinkhole and local caching resolver featuring built-in DNSSEC validation flags and native integration with Unbound as a local validating recursor.

- **[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)** [![GitHub_Stars](https://img.shields.io/github/stars/AdguardTeam/AdGuardHome?style=social&color=white)](https://github.com/AdguardTeam/AdGuardHome/stargazers)  
  Popular self-hosted open-source network-wide DNS server and recursive proxy supporting upstream and local DNSSEC validation, DNS-over-HTTPS, and DNS-over-QUIC.

- **[CoreDNS](https://github.com/coredns/coredns)** [![GitHub_Stars](https://img.shields.io/github/stars/coredns/coredns?style=social&color=white)](https://github.com/coredns/coredns/stargazers)  
  CNCF graduated open-source, cloud-native DNS server written in Go featuring a flexible plugin architecture (`dnssec`, `sign`, `forward`) for Kubernetes and dynamic service discovery.

- **[dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/DNSCrypt/dnscrypt-proxy?style=social&color=white)](https://github.com/DNSCrypt/dnscrypt-proxy/stargazers)  
  Flexible open-source DNS proxy supporting encrypted DNS protocols (DNSCrypt, DoH, Oblivious DoH) and enforcement of DNSSEC-validating upstream servers.

- **[Technitium DNS Server](https://github.com/TechnitiumSoftware/DnsServer)** [![GitHub_Stars](https://img.shields.io/github/stars/TechnitiumSoftware/DnsServer?style=social&color=white)](https://github.com/TechnitiumSoftware/DnsServer/stargazers)  
  Full-featured, cross-platform open-source authoritative and recursive DNS server written in C#/.NET with an intuitive web GUI, one-click DNSSEC zone signing, and automated key rollovers.

- **[miekg/dns (Go DNS Library)](https://github.com/miekg/dns)** [![GitHub_Stars](https://img.shields.io/github/stars/miekg/dns?style=social&color=white)](https://github.com/miekg/dns/stargazers)  
  De-facto standard open-source DNS library in Go implementing complete wire-format parsing, `RRSIG`/`DNSKEY`/`DS`/`NSEC3` record creation, and cryptographic signing for custom DNS tools.

- **[Blocky](https://github.com/0xERR0R/blocky)** [![GitHub_Stars](https://img.shields.io/github/stars/0xERR0R/blocky?style=social&color=white)](https://github.com/0xERR0R/blocky/stargazers)  
  Fast, lightweight open-source DNS proxy and ad-blocker written in Go supporting DNSSEC-validating upstream resolvers, DoH/DoT, and Prometheus metrics.

- **[Hickory DNS (formerly Trust-DNS)](https://github.com/hickory-dns/hickory-dns)** [![GitHub_Stars](https://img.shields.io/github/stars/hickory-dns/hickory-dns?style=social&color=white)](https://github.com/hickory-dns/hickory-dns/stargazers)  
  Memory-safe, modern open-source DNS client, recursive resolver, and authoritative server written in Rust featuring native DNSSEC cryptographic validation and signing.

- **[NLnet Labs Unbound](https://github.com/NLnetLabs/unbound)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/unbound?style=social&color=white)](https://github.com/NLnetLabs/unbound/stargazers)  
  Industry-standard validating, recursive, and caching open-source DNS resolver implementing strict DNSSEC chain-of-trust validation, QNAME minimization, and DNS-over-TLS/HTTPS.

- **[PowerDNS Authoritative Server & dnsdist (`PowerDNS/pdns`)](https://github.com/PowerDNS/pdns)** [![GitHub_Stars](https://img.shields.io/github/stars/PowerDNS/pdns?style=social&color=white)](https://github.com/PowerDNS/pdns/stargazers)  
  Flagship open-source authoritative DNS server supporting live on-the-fly DNSSEC signing, Front-Signing (pre-signed zones), automated KSK/ZSK management via `pdnsutil`, SQL/LMDB backends, and the `dnsdist` DNS-aware load balancer.

- **[DNSControl (Stack Exchange)](https://github.com/StackExchange/dnscontrol)** [![GitHub_Stars](https://img.shields.io/github/stars/StackExchange/dnscontrol?style=social&color=white)](https://github.com/StackExchange/dnscontrol/stargazers)  
  Opinionated open-source Domain Specific Language (DSL) and CLI for version-controlling and deploying DNS records and DNSSEC toggles across providers.

- **[OctoDNS (GitHub)](https://github.com/octodns/octodns)** [![GitHub_Stars](https://img.shields.io/github/stars/octodns/octodns?style=social&color=white)](https://github.com/octodns/octodns/stargazers)  
  Open-source "DNS as Code" tool enabling teams to manage DNS zones, records, and DNSSEC configurations declaratively across multiple providers in Git.

- **[MassDNS](https://github.com/blechschmidt/massdns)** [![GitHub_Stars](https://img.shields.io/github/stars/blechschmidt/massdns?style=social&color=white)](https://github.com/blechschmidt/massdns/stargazers)  
  High-performance DNS stub resolver for bulk lookups and security reconnaissance, capable of resolving millions of domains rapidly.

- **[dnsx (ProjectDiscovery)](https://github.com/projectdiscovery/dnsx)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/dnsx?style=social&color=white)](https://github.com/projectdiscovery/dnsx/stargazers)  
  Fast, multi-purpose DNS toolkit for running multiple DNS queries, validating DNSSEC/record chains, and automating security reconnaissance workflows.

- **[dnspython](https://github.com/rthalley/dnspython)** [![GitHub_Stars](https://img.shields.io/github/stars/rthalley/dnspython?style=social&color=white)](https://github.com/rthalley/dnspython/stargazers)  
  Comprehensive open-source DNS toolkit for Python supporting full DNSSEC signature validation, zone transfers (`AXFR`/`IXFR`), dynamic updates, and DoH/DoT queries.

- **[encrypted-dns-server](https://github.com/jedisct1/encrypted-dns-server)** [![GitHub_Stars](https://img.shields.io/github/stars/jedisct1/encrypted-dns-server?style=social&color=white)](https://github.com/jedisct1/encrypted-dns-server/stargazers)  
  High-performance, easy-to-configure DNSCrypt and DoH server written in Rust with built-in caching, DNSSEC forwarding, and metrics.

- **[DNSViz](https://github.com/dnsviz/dnsviz)** [![GitHub_Stars](https://img.shields.io/github/stars/dnsviz/dnsviz?style=social&color=white)](https://github.com/dnsviz/dnsviz/stargazers)  
  Open-source tool and visualization suite for analyzing and auditing the authentication chain of a DNSSEC-signed domain name, pinpointing broken `DS` delegations and expired signatures.

- **[SoftHSMv2](https://github.com/softhsm/SoftHSMv2)** [![GitHub_Stars](https://img.shields.io/github/stars/softhsm/SoftHSMv2?style=social&color=white)](https://github.com/softhsm/SoftHSMv2/stargazers)  
  Open-source software PKCS#11 Hardware Security Module (HSM) used with Knot DNS, PowerDNS, and OpenDNSSEC to protect DNSSEC private signing keys.

- **[BIND 9 (ISC)](https://github.com/isc-projects/bind9)** [![GitHub_Stars](https://img.shields.io/github/stars/isc-projects/bind9?style=social&color=white)](https://github.com/isc-projects/bind9/stargazers)  
  Pioneering open-source DNS suite providing both authoritative and recursive DNSSEC capabilities, including `dnssec-policy` for completely automated key generation and rollovers.

- **[NLnet Labs NSD (Name Server Daemon)](https://github.com/NLnetLabs/nsd)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/nsd?style=social&color=white)](https://github.com/NLnetLabs/nsd/stargazers)  
  Ultra-fast, lightweight, security-focused authoritative-only open-source DNS server trusted by root and TLD operators for serving DNSSEC-signed zones with minimal memory footprint.

- **[Zonemaster](https://github.com/zonemaster/zonemaster)** [![GitHub_Stars](https://img.shields.io/github/stars/zonemaster/zonemaster?style=social&color=white)](https://github.com/zonemaster/zonemaster/stargazers)  
  Joint open-source DNS testing framework developed by AFNIC and The Swedish Internet Foundation performing deep health, delegation, and DNSSEC validation audits.

- **[getdns](https://github.com/getdnsapi/getdns)** [![GitHub_Stars](https://img.shields.io/github/stars/getdnsapi/getdns?style=social&color=white)](https://github.com/getdnsapi/getdns/stargazers)  
  Modern asynchronous DNS API library with native DNSSEC validation, DANE/TLSA verification, and Stubby DNS-over-TLS support.

- **[NLnet Labs `ldns` & `drill`](https://github.com/NLnetLabs/ldns)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/ldns?style=social&color=white)](https://github.com/NLnetLabs/ldns/stargazers)  
  Foundational open-source C library and `drill` diagnostic CLI engineered specifically for DNSSEC debugging, tracing chains of trust (`drill -TD`), and signing zone files (`ldns-signzone`).

- **[Knot DNS & Knot Resolver](https://github.com/CZ-NIC/knot)** [![GitHub_Stars](https://img.shields.io/github/stars/CZ-NIC/knot?style=social&color=white)](https://github.com/CZ-NIC/knot/stargazers)  
  High-performance, authoritative-only open-source DNS server developed by CZ.NIC featuring fully automated DNSSEC signing, zero-downtime key rollovers, NSEC3, and PKCS#11 HSM support.

- **[OpenDNSSEC](https://github.com/opendnssec/opendnssec)** [![GitHub_Stars](https://img.shields.io/github/stars/opendnssec/opendnssec?style=social&color=white)](https://github.com/opendnssec/opendnssec/stargazers)  
  Dedicated open-source turnkey DNSSEC signing engine acting as a bump-in-the-wire signer that automates key lifecycle management, HSM integration (PKCS#11), and zone signing.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-DNS-Security-Extensions-DNSsec&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-DNS-Security-Extensions-DNSsec&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome DNS Security Extensions (DNSSEC)**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new DNSSEC tools, benchmarks, or updates
- 📢 **Sharing** it with your SecOps, DevOps, and networking communities

You can also support my open-source work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**! ☕
