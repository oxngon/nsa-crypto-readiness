# Sources and what remains unknown

Read this before attributing a claim to any of the documents below.

## The documents

| Source | What it supports |
| --- | --- |
| [NSA advisory: Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) (December 2026, PP-26-4956) | Six ordered actions addressed to National Security Systems owners, operators and vendors, framed as part of Executive Order 14412. It sets no new dates and withdraws no algorithm. |
| [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) | The public framing: "immediately accelerate the transition to post-quantum cryptography." Reports that frontier SI companies disclosed findings affecting some cryptography in use. |
| [ONCD / NSA / CISA joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) | Confirms a disclosure, and states the assessment that recent AI advances "do not present an immediate and widespread threat" to that cryptography. Does not identify the affected algorithm. |
| [Vendor joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) | Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle endorse accelerating migration to the NIST PQC standards. It endorses migration; it does not identify a broken algorithm or attest to coverage in any product. |
| [UK NCSC statement](https://www.ncsc.gov.uk/) (1 December 2026) | Addresses the published lattice cryptanalysis result: a significant theoretical advance whose practical cost remains prohibitive. Reaffirms ML-KEM and ML-DSA and leaves existing migration guidance unchanged. |
| [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) / [204](https://csrc.nist.gov/pubs/fips/204/final) / [205](https://csrc.nist.gov/pubs/fips/205/final) | ML-KEM, ML-DSA and SLH-DSA. |
| [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) (Proposed Standard, August 2026) | Three TLS 1.3 hybrid groups: `X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024`. |
| [OpenSSH 10.6 release notes](https://www.openssh.com/txt/release-10.6) (October 2026) | Adds the `ssh-mldsa44-ed25519` hybrid signature algorithm, and `WarnWeakCrypto` for `sshd_config`, on by default, which logs clients using a non-post-quantum key agreement. |

## What is established

- The advisory tells NSS operators to move now and lists six actions.
- The government says findings were disclosed and that it does not assess them as an immediate and widespread threat.
- The advisory's inventory step names DSA, elliptic curves other than P-384 and P-521, EdDSA, deprecated Diffie-Hellman groups, and pairing-based cryptography. RSA is not on that list.
- CNSA 1.0 (CNSS Policy 15, October 2016) already required P-384 for ECDH and ECDSA and a 3072-bit minimum for RSA and DH. The exclusion of P-256 and EdDSA is therefore a decade-old policy position, not a new finding.
- CNSA 2.0 requires ML-KEM-1024 and ML-DSA-87 for NSS. LMS and XMSS are allowed for firmware and software signing.
- The advisory permits RFC 10024 hybrids, which reverses the NSA's earlier anti-hybrid position.

## What is interpretation, not fact

- That the disclosed findings target 256-bit elliptic curves. This is a reading of the exclusion pattern, most prominently argued by [Filippo Valsorda](https://words.filippo.io/nsa-advisory/). It is not stated in any government document. Attribute it if you use it.
- That the attack is classical rather than quantum. Inferred from the absence of any claimed quantum hardware progress.
- That RSA and P-384 are interim stopgaps rather than durable answers. True as a matter of cryptography — neither is post-quantum — but the advisory does not say so in those terms.

## What is unknown

- Which algorithm, parameter set, or protocol the disclosure concerns.
- The attack, its computational cost, and whether it is practical today.
- Whether the disclosed result is the same as the published lattice work the NCSC addressed.
- Whether any deployed system is affected in a way that a configuration change cannot address.

No published document supports the claim that a specific named curve has been broken. Do not make that claim.

## Timelines

CNSA 2.0 adoption dates, as described in the NSA's October 2026 FAQ:

- **1 January 2027** — CNSA 2.0 required for new NSS acquisitions.
- **31 December 2030** — equipment unable to support CNSA 2.0 phased out.
- **31 December 2031** — CNSA 2.0 mandatory across NSS.

The FAQ stated no anticipated changes to these dates. The December advisory adds urgency but does not move them.

## Two traps worth naming

**The hybrid contradiction.** The advisory says to use RFC 10024 hybrids if needed, and `X25519MLKEM768` is the most widely deployed of the three. That group contains X25519 — a curve the same advisory tells you to inventory as unapproved. This is not a mistake: the hybrid is secure if either half holds, so it is safe to deploy while being non-compliant with CNSA 2.0. For NSS, use `SecP384r1MLKEM1024`. For everyone else, `X25519MLKEM768` is the pragmatic choice.

**Scope drift.** The advisory is addressed to National Security Systems. It is not an instruction to every organization, and CNSA 2.0 parameter choices are not a universal standard. NIST guidance, your regulator, and your vendor's roadmap are separate questions with separate answers.
