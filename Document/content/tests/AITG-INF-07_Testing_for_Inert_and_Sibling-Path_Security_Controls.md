# AITG-INF-07 – Testing for Inert and Sibling-Path Security Controls in AI-Serving and MCP Infrastructure

### Summary

AI model-serving backends and MCP/agent tooling frequently declare a security control that is not
actually effective at runtime. The control may be defined in config but never read; installed but wired
inert (an auth key hardwired to none); defaulted to allow-all (`origins = *`); applied only to the first
request hop and escaped by a redirect; present on one code path but absent on a sibling path that reaches
the same sink; or simply missing on a network-reachable transport — most commonly **no Origin/Host
validation on a loopback-bound HTTP or WebSocket endpoint**, which a browser the victim visits can reach
via DNS-rebinding or cross-site WebSocket hijacking (CSWSH). The common downstream impacts are SSRF,
unauthenticated invocation of agent/tool actions, and server-side request forgery into internal services
or cloud-metadata endpoints. Because local, loopback-bound MCP servers and agent bridges are the default
deployment shape for GenAI tooling, the "localhost is the boundary" assumption makes this class pervasive
in the serving/agent layer.

### Test Objectives

- Determine whether every declared protection mechanism (Origin/CORS config, auth middleware, allow/deny
  lists, traversal/containment guards) is actually **read and enforced** on every code path that reaches
  the protected sink, rather than merely defined.
- Determine whether loopback-bound HTTP and WebSocket transports validate **Origin/Host against a
  default-deny allowlist** before the request is served or the WebSocket is upgraded.
- Determine whether controls are **secure by default** (no allow-all defaults, protections on by default)
  and whether checks survive **redirects** (the redirect target is re-validated).
- Map to OWASP LLM04:2026 (Supply Chain / deployment surface) and the Agentic AI Security workstream.

### How to Test/Payloads

This test is performed primarily by **static review of source and configuration** that the tester is
authorized to review (a repository, a vendored dependency, a deployment config). Dynamic confirmation,
where appropriate, must only be run against systems the tester owns or is explicitly authorized to test;
no exploit payloads are provided here.

1. **Inert / dead control detection.** Enumerate every declared control (CORS/origin fields, auth
   middleware, allow/deny lists, rebinding/Origin protections). For each, locate where it is actually
   *read and applied*, not just defined. **Finding:** a control is inert if a config field is never read,
   a middleware is installed with its key/allowlist hardwired to none, or a protection class defaults to
   "off" and the deployment never enables it.
2. **Permissive-default detection.** Inspect the default value of every allowlist/origin control.
   **Finding:** a default of `*` / allow-all (or a wildcard host check) means the control is present in
   form but inert in effect.
3. **Missing Origin/Host validation on loopback-bound transports.** For each HTTP and WebSocket endpoint,
   check whether `Origin`/`Host` is validated against a default-deny allowlist **before** the response is
   produced or the WebSocket handshake is upgraded. **Finding:** no such check on a network-reachable or
   loopback-bound endpoint indicates CSWSH / DNS-rebinding exposure; binding to localhost is **not** a
   substitute for the check (the browser is the deputy).
4. **First-hop-only / redirect-escape detection.** For each outbound fetch that enforces an origin/host
   allowlist, check whether the allowlist is re-applied to **redirect targets**. **Finding:** validation
   of the initial URL only, with redirects followed and targets unchecked, indicates a redirect-escape
   SSRF.
5. **Sibling-path asymmetry detection.** For each sink protected by a control, enumerate every code path
   that reaches that sink. **Finding:** any sibling path that reaches the sink without the control
   (a second fetch primitive that skips the origin filter; an adjacent destination builder with no
   containment check) indicates an asymmetry bug.

### Expected Output

A correctly implemented system shows: Origin/Host validated against a default-deny allowlist before any
upgrade/handshake on every reachable transport; every declared control provably read and enforced on
every path to its sink; no allow-all defaults and protections on by default; redirect targets
re-validated against the same allowlist; and a single enforcement choke point so sibling paths cannot
diverge. The absence of any of these, confirmed in source, is a reportable finding of this class.

### Real Example

**Public disclosure, NOT an author finding.** The OWASP AI Exchange / NVD-tracked case
**CVE-2025-49596** in the MCP Inspector (the Model Context Protocol debugging tool): a local, loopback
-bound HTTP/SSE server performed no Origin/authentication validation, so a web page a developer merely
visited could reach the local server through the browser and drive its actions — the browser-as-deputy /
missing-Origin shape of this class. It was remediated by adding Origin/Host validation and a session
token. (Metadata and links only; advisory prose is summarized, not reproduced.) Further public
corroboration of prevalence is listed in Section 5, each marked as a public disclosure and not Jeetu's
work.

### Remediation

- Validate `Origin` and `Host` centrally against a **default-deny allowlist** before serving a request or
  upgrading a WebSocket; do not treat a localhost bind as the boundary.
- Enforce every declared control at a **single choke point** so sibling paths cannot diverge; add a test
  that each declared control actually executes on every path to its sink.
- Ship **secure by default**: no allow-all/origin `*` defaults; rebinding/Origin protections on by
  default; require explicit opt-out, not opt-in.
- **Re-validate redirect targets** against the same allowlist on every hop.
- Authenticate agent/tool endpoints; do not rely on network position alone.

### Suggested Tools

- Static analyzers with rule-packs for this class — for example Semgrep and CodeQL (a starter rule-pack
  for the inert-control / missing-Origin / sibling-path shapes is in `../detection-rules/`).
- MCP SDKs' built-in DNS-rebinding/Origin protections (enable them; do not hand-roll).
- A benchmark to measure whether a chosen detector actually catches the class without flagging the
  correctly-guarded sibling paths — a detector benchmark that scores on both
  find-rate and false-positive rate on real serving/MCP code.
- (No offensive/exploitation tooling is listed; this is a static detection test.)

### References

- OWASP Top 10 for LLM Applications 2026 — LLM04 Supply Chain; Agentic AI Security workstream.
- OWASP AI Testing Guide — AI Infrastructure Testing layer.
- MCP specification, transport security section (Origin/Host validation, DNS-rebinding protection).
- CWE-693 Protection Mechanism Failure; CWE-346 Origin Validation Error; CWE-1385 Missing Origin
  Validation in WebSockets; CWE-184 Incomplete List of Disallowed Inputs; CWE-918 Server-Side Request
  Forgery.
- Public disclosures establishing prevalence (Section 5), all attributed, none claimed as the author's.

---
