# Lab 01: HTTP Response Header & Caching Analysis

- **Lab ID:** `LAB-01-HTTP`
- **Category:** Web & Network Forensics / Reconnaissance Triage
- **Tools Used:** Browser DevTools (Network tab), `curl`
- **Scope:** Public HTTP response header inspection on anonymized test targets (no active exploitation or intrusive scanning).

## 1. Objective
Analyze HTTP response headers to understand redirect chains, caching validators, compression negotiation, and how to distinguish origin server fingerprints from intermediary CDN or WAF layers.

## 2. Methodology
1. Captured response headers using browser DevTools and CLI requests (`curl -I -s -D -`).
2. Traced redirect chains (`301 Moved Permanently`) over `HTTP/2` to observe downstream `Location` handling.
3. Compared exposed server/OS banners (`Server`, `Last-Modified`) alongside caching and encoding headers (`ETag`, `Cache-Control`, `Vary`, `Accept-Encoding`).
4. Replaced target domains, session cookies, and IP addresses with documentation placeholders before publishing.

## 3. Sanitized Findings & Observations

| Observation Area | Header(s) Inspected | Sample Pattern (Sanitized) | Analyst Interpretation |
|---|---|---|---|
| **Redirect & Protocol** | `:status`, `Location` | `HTTP/2 301` -> `https://target.example/` | Confirms canonicalization/HTTPS enforcement and protocol downgrade/upgrade behavior. |
| **Server Fingerprinting** | `Server`, `Last-Modified` | `Apache` (`Ubuntu`), static `Last-Modified` timestamp | Suggests an Apache/Ubuntu origin stack, though `Server` strings are frequently altered or masked by reverse proxies. |
| **Entity Validation** | `ETag` | Strong (`"abc123"`) vs. Weak (`W/"abc123-gzip"`) | Strong ETags indicate byte-for-byte equivalence; weak (`W/`) ETags indicate semantic equivalence and commonly appear when dynamic compression is applied. |
| **Encoding Negotiation** | `Accept-Encoding`, `Content-Encoding`, `Vary` | `Accept-Encoding: gzip, deflate, br` | Requesting different encodings changes response representation and can trigger weak ETags or proxy cache separation via `Vary: Accept-Encoding`. |

## 4. Distinguishing Origin vs. CDN/WAF Headers
A core takeaway from this lab is that a single header like `Server` is unreliable on its own:
- **Masking & Spoofing:** CDNs and WAFs routinely rewrite, strip, or spoof `Server` headers to conceal backend infrastructure.
- **Corroborating Signals:** Cross-checking `ETag` formatting, `Last-Modified` consistency, `Cache-Control`, `Vary`, and proxy-specific response headers provides a stronger indicator of whether a response came from the origin server or an edge cache.
- **Forensic Relevance:** During incident triage or phishing/malicious-site reviews, header inconsistencies help analysts separate front-end proxy infrastructure from backend hosting behavior.

## 5. Limitations & Notes
- Header inspection reflects a point-in-time passive observation and does not confirm backend patch levels or vulnerability status.
- All live domain names and request/response identifiers have been scrubbed from this report.
