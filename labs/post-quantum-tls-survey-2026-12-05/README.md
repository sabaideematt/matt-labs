# Post-Quantum TLS Adoption in Big Finance

**Measurement date:** December 5, 2026 (US Central time) · **Scope:** 13 selected major US financial institutions, 26 public hostnames (apex and www).

A point-in-time survey of externally observable TLS capabilities, including hybrid post-quantum key exchange, certificate-chain characteristics and inferred edge infrastructure. This is a personal research lab, not an assessment of enterprise-wide security or quantum readiness.

## Results at a glance

| Metric | www | Apex | Total |
|---|---:|---:|---:|
| Hostnames measured | 13 | 13 | 26 |
| TLS 1.3 supported | 11 | 10 | 21 |
| X25519MLKEM768 supported | 11 (84.6%) | 8 (61.5%) | 19 (73.1%) |
| TLS 1.3 supported; hybrid PQ not observed | 0 | 2 | 2 |
| TLS 1.2 maximum observed | 2 | 3 | 5 |
| TLS 1.3 + hybrid PQ + no P-256 CA observed (excluding provisional chains) | 9 | 6 | 15 |
| Same three criteria including provisional BofA results | 10 | 7 | 17 |
| P-256 CA positively identified | 1 | 1 | 2 |

## Methodology

- Qualys SSL Labs was used for 24 hostnames; Internet.nl was used for both Bank of America hostnames because SSL Labs did not scan them.
- **Hybrid PQ** means observed support for the TLS 1.3 hybrid key establishment group `X25519MLKEM768`. A client must also support and negotiate the group to obtain its protection.
- **P-256 CA observed** means a CA certificate presented in an observed served chain uses an ECDSA P-256 (secp256r1) public key. A P-256 leaf key does not count. "No" means no such CA was observed in the inspected served chains, not proof that every possible chain is free of P-256 CAs.
- A hostname is positive for a feature if **any** tested endpoint serving it supports that feature. Negative observations do not establish absence across untested IP addresses, client profiles, regions or future configurations. The PayPal apex was observed on Fastly and Cloudflare infrastructure.
- Edge attribution is inferred from publicly observable DNS, IP ownership and HTTP server signatures; it is not confirmation of vendor contracts, physical deployment or the exact TLS termination component.
- Dates in scanner reports may be December 6 UTC, corresponding to December 5 in US Central time. SSL Labs URLs are hostname-specific, mutable report lookups: cached results can expire and subsequent scans can differ. Internet.nl URLs are result-specific links. The tables below preserve the reported December 5 observations, not whatever the links display later.

## WWW hostnames — hybrid PQ supported on 11 of 13

| Institution | Hostname | Observed edge provider / technology | TLS 1.3 | Hybrid PQ | P-256 CA observed | Scan |
|---|---|---|---|---|---|---|
| Wells Fargo | `www.wellsfargo.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.wellsfargo.com) |
| Bank of America | `www.bankofamerica.com` | Akamai | Yes | Yes | Unknown (1) | [Internet.nl](https://internet.nl/site/www.bankofamerica.com/4466307/) |
| Goldman Sachs | `www.goldmansachs.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.goldmansachs.com) |
| Capital One | `www.capitalone.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.capitalone.com) |
| American Express | `www.americanexpress.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.americanexpress.com) |
| Visa | `www.visa.com` | Cloudflare | Yes | Yes | Yes | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.visa.com) |
| PayPal | `www.paypal.com` | Fastly | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.paypal.com) |
| Fidelity | `www.fidelity.com` | Akamai | Yes | Yes (2) | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.fidelity.com) |
| Chase | `www.chase.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.chase.com) |
| Schwab | `www.schwab.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.schwab.com) |
| Mastercard | `www.mastercard.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.mastercard.com) |
| Citi | `www.citi.com` | Akamai | No (1.2 max) | No | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.citi.com) |
| Morgan Stanley | `www.morganstanley.com` | Akamai | No (1.2 max) | No | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=www.morganstanley.com) |

## Apex hostnames — hybrid PQ supported on 8 of 13

| Institution | Hostname | Observed edge provider / technology | TLS 1.3 | Hybrid PQ | P-256 CA observed | Scan |
|---|---|---|---|---|---|---|
| Wells Fargo | `wellsfargo.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=wellsfargo.com) |
| Bank of America | `bankofamerica.com` | Amazon CloudFront | Yes | Yes | Unknown (1) | [Internet.nl](https://internet.nl/site/bankofamerica.com/4466384/) |
| Goldman Sachs | `goldmansachs.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=goldmansachs.com) |
| Capital One | `capitalone.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=capitalone.com) |
| American Express | `americanexpress.com` | Akamai | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=americanexpress.com) |
| Visa | `visa.com` | Cloudflare | Yes | Yes | Yes | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=visa.com) |
| PayPal | `paypal.com` | Fastly / Cloudflare | Yes | Yes | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=paypal.com) |
| Fidelity | `fidelity.com` | Akamai | Yes | Yes (2) | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=fidelity.com) |
| Chase | `chase.com` | F5 BIG-IP (inferred) | Yes | No | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=chase.com) |
| Schwab | `schwab.com` | F5 BIG-IP (inferred) | Yes | No | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=schwab.com) |
| Mastercard | `mastercard.com` | F5 BIG-IP (inferred) | No (1.2 max) | No | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=mastercard.com) |
| Citi | `citi.com` | Akamai | No (1.2 max) | No | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=citi.com) |
| Morgan Stanley | `morganstanley.com` | Akamai | No (1.2 max) | No | No | [SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=morganstanley.com) |

(1) Bank of America's certificate-chain results remain provisional: Internet.nl displayed an RSA-2048 leaf and RSA-2048 issuing CA, with no P-256 CA identified in the displayed information, but did not enumerate the full served chain. Its apex test also negotiated `SecP256r1MLKEM768` in addition to `X25519MLKEM768`; the former is unrelated to Chrome's restriction on CA signing keys. The apex edge is inferred to be Amazon CloudFront from the tested address (3.173.22.90).

(2) The corrected December 5 SSL Labs readings for Fidelity show hybrid PQ support; an independent December 3 scan reportedly did not observe it. This difference is a measurement discrepancy, not proof of a configuration rollback or regional variation.

## Key findings

- All 11 www hostnames offering TLS 1.3 also offered hybrid PQ. Citi and Morgan Stanley were the only two www hostnames where TLS 1.3 and hybrid PQ were not observed.
- All nine TLS 1.3-capable www hostnames attributed to Akamai supported hybrid PQ. Akamai documents that client-to-edge PQ is enabled by default on Standard and Enhanced TLS hostnames with TLS 1.3 enabled. The pattern is consistent with provider defaults accelerating adoption, but the survey cannot determine whether individual institutions conducted dedicated migration projects or who selected a deployment setting.
- Chase, Schwab and Mastercard returned HTTP 301 redirects at the tested apex endpoints, with `BigIP` server signatures. Their www endpoints were attributed to Akamai and supported hybrid PQ. An apex-only survey would understate observed adoption for these three institutions. The signature does not establish that the institutions lack CDNs elsewhere or that F5 necessarily terminates TLS.
- Visa was the only institution where a P-256 CA was positively identified (both hostnames). The observed ECC chain includes Cloudflare TLS Issuing ECC CA 3; an alternative RSA chain was also observed. Google's planned March 15, 2027 distrust of P-256 CA keys creates potential compatibility exposure for the affected path, not a prediction of an outage. Certificate replacement or selection changes could resolve the issue.

## Limitations and reproducibility

The sample is small and nonrandom. These measurements describe selected public hostnames, not login flows, all customer traffic, edge-to-origin TLS, internal systems or enterprise-wide cryptographic posture. Hybrid key establishment does not establish post-quantum authentication; certificate-based authentication was classical in the observed configurations. Served-chain observations are not a complete browser trust-path evaluation.

To reproduce, open the scan links above and inspect the tested hostname/IP, timestamp, protocol support, supported named/PQC groups and all available additional certificate entries (excluding the leaf). Where multiple IP addresses or certificate variants are shown, record each separately. Results may vary by time, region, IP, server configuration and client capabilities.

The scan URLs are provided for follow-up, not as immutable evidence of the original measurement. A complete dated report archive, per-IP evidence and any supplementary written report are separate artifacts and are not included in this initial repository entry.

## References

- [Qualys SSL Labs server test](https://www.ssllabs.com/ssltest/)
- [Internet.nl website test](https://internet.nl/)
- [Akamai — Post Quantum Cryptography (PQC) Client to Edge](https://techdocs.akamai.com/property-mgr/docs/pqc-client-to-edge)
- [Google Chrome Security Team — Keeping HTTPS Connections Safe in Chrome (December 3, 2026)](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
