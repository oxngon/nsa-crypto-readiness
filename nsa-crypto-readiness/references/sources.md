# Sources and what remains unknown

Read this before attributing a claim to any document below. Quotes are verbatim; anything in your own words is marked as interpretation.

## Timeline

- **16 November 2026** — Anthropic shares results with members of the Cryptography Incident Review Group (CIRG) before publication, per CIRG's own assessment.
- **30 November 2026** — Anthropic publishes four papers on lattices, described by Anthropic as found by an internal AI model. One presents a quantum algorithm attacking module-lattice problems faster than previously known methods as one dimension grows.
- **1 December 2026** — NCSC publishes its statement. ONCD, NSA and CISA publish the joint statement. NSA publishes its advisory and press release.
- **2 December 2026** — Vendor joint statement published.

## The documents

| Source | What it supports |
| --- | --- |
| [NSA advisory: Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) (PP-26-4956) | Six ordered actions, addressed to NSS owners, operators and vendors, framed as part of Executive Order 14412. Sets no new dates and withdraws no algorithm. |
| [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) | The public framing: "immediately accelerate the transition to post-quantum cryptography." |
| [ONCD / NSA / CISA joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) | Confirms a disclosure by SI companies, and states the assessment that recent AI advances "do not present an immediate and widespread threat" to that cryptography. Does not identify the affected algorithm. |
| [Vendor joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) | Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, [OI] and Oracle endorse accelerating migration to the NIST PQC standards. It endorses migration; it does not identify a broken algorithm or attest to coverage in any product. |
| [NCSC statement on recent post-quantum cryptography research](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) (1 December 2026) | Ollie Whitehouse, NCSC CTO, addresses the Anthropic papers directly. Quoted below. |
| [NCSC migration timelines](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) (March 2025) | UK dates: 2031 for early, highest-priority migration; 2035 for completion. |
| [CNSA 2.0 and Quantum Computing FAQ](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF) (October 2026) | The CNSA 2.0 adoption dates and parameter choices. Quoted below. |
| [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html) (Proposed Standard, August 2026) | Defines three TLS 1.3 hybrid groups. Assigns none of them to a deployment. |
| [OpenSSH 10.6 release notes](https://www.openssh.com/txt/release-10.6) (October 2026) | Adds `ssh-mldsa44-ed25519` and `WarnWeakCrypto`. |
| [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/) (Cloudflare, 1 December 2026) | The strongest technical rebuttal published. Aumasson, Galicer, Patton and Westerbaan on the Anthropic lattice papers. Quoted below. |
| [Project Quantum Leap](https://blog.cloudflare.com/project-quantum-leap/) (Cloudflare, 2 December 2026) | Moves the target for being fully post-quantum from 2029 to 2027, with dated milestones. The best available evidence that the schedule is real. Quoted below. |
| [Post-quantum cryptography is breaking government censors](http://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors) (xetera.dev, 28 November 2026) | First-hand measurements of a split ClientHello against Turkish DPI: 1,184-byte ML-KEM-768 key, 1,267-byte hybrid key share, 1,721-byte ClientHello, ~5% fail-open rate across two ISPs. One user's tests, and the author says so. |
| [F5 K000160437](https://my.f5.com/s/article/K000160437) (March 2026) | Vendor confirmation that segmented ClientHellos break devices and iRules that assume a single segment. The authoritative operational source; prefer it over the blog for the mechanism. |
| [WireGuard protocol and cryptography](https://www.wireguard.com/protocol/) | The primitives, and the fact that there is no negotiation: Curve25519 for ECDH, ChaCha20-Poly1305, BLAKE2s, `Noise_IK`. The basis for the WireGuard section. |
| [Rosenpass whitepaper](https://rosenpass.org/) (revision dated 2026-10-19) | A post-quantum key exchange that supplies WireGuard's pre-shared key: Classic McEliece for static keys, Kyber for ephemeral, renegotiated every two minutes. Uses Kyber from the NIST competition, not finalised ML-KEM. |
| [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) / [204](https://csrc.nist.gov/pubs/fips/204/final) / [205](https://csrc.nist.gov/pubs/fips/205/final) | ML-KEM, ML-DSA, SLH-DSA. |

`media.defense.gov` returns HTTP 403 to `curl` and to headless browsers from some networks. An ordinary document extractor usually succeeds. If a reader cannot open the advisory, quote from a cached copy rather than paraphrasing from memory.

## What the advisory actually says

On the inventory step:

> Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).

That is a conformance check against two published suites. It is not a list of newly broken algorithms, and RSA is not on it.

On hybrids:

> If needing a hybrid key exchange, configure according to IETF RFC 10024 specifications.

Conditional, and it names a specification rather than a group.

On roots:

> Verify the use of RSA 3K or P-384 as the base size for roots when updating infrastructure.

Its opening also states the ordering rationale: "quick wins with the broadest reach first: starting with gaining visibility, updating TLS and trust/signing dependencies, enabling needed capabilities through updates and upgrades, and containing what cannot yet be remediated."

## What NCSC actually says

> While this is significant theoretical work, it does not represent a threat to the standardised and deployed lattice-based post-quantum cryptography algorithms ML-KEM and ML-DSA. The research presents a theoretical quantum attack, but the resources needed to turn this into a practical cryptographic attack are enormous and far beyond the capabilities of any realistic future computer.

> Our advice to organisations remains unchanged.

Note what this establishes: the disclosed research, as the NCSC describes it, concerns **the PQC standards themselves**, not elliptic-curve cryptography. It is a quantum attack on lattice problems, assessed as impractical.

## What CNSA 2.0 actually says

From the October 2026 FAQ, quoting CNSSP 15:

> by January 1, 2027, CNSA 2.0 algorithms will be required in all new acquisitions for NSS
>
> By December 31, 2030, all NSS equipment and services that cannot support CNSA 2.0 must be phased out unless otherwise granted an exception.
>
> By December 31, 2031, CNSA 2.0 algorithms are mandated for use, unless otherwise noted, to achieve full QR for NSS.

CNSA 2.0 specifies ML-KEM-1024 and ML-DSA-87 for NSS, with LMS and XMSS permitted for firmware and software signing. The advisory adds urgency but does not move these dates.

## What Cloudflare says

On the lattice research, from *Post-quantum cryptography is still safe*:

> This research is purely theoretical, and does not impact the security of deployed cryptosystems.

> Anthropic's research comes amidst a flurry of rumors around the reliability of virtually all cryptography we depend on, from RSA to elliptic curve cryptography to lattices. However, nothing indicates a practical threat.

On why the quantum attack is not usable, with the numbers:

> The algorithms require a quantum computer of humongous size, with at least billions of logical quantum bits (qubits) for a straightforward implementation. In comparison, today's quantum computers have of the order of thousands of qubits, and a 10× to 100× scaling is necessary to break classical cryptography. Which means quantum computers are far more likely to break elliptic curves and RSA before lattices.

> executing the algorithm on parameters deployed in practice would require more resources than are available in our galaxy

> the actual complexity to attack ML-DSA would be of the order of 2x, for values of x greater than a thousand, whereas the target security level is 2^128 for the smaller ML-DSA instance.

Note the ordering claim, which is the reverse of the panic reading: ECC and RSA fall *before* lattices. That is the standard argument for post-quantum migration, not evidence that elliptic-curve cryptography has fallen.

On the acceleration, from *Project Quantum Leap*:

> Last year we announced we planned to be fully post-quantum by 2029. We are accelerating that plan to complete the work next year, 2027.

Its milestones: all key system components post-quantum by end of 2026; ready to issue Merkle Tree Certificates in Q1 2027; post-quantum JWT, TLS and SSH across internal and customer-facing interfaces in Q2 2027; everything fully post-quantum by end of 2027, with critical vendors mandated to use PQC.

It also states the encryption-before-authentication reasoning independently:

> Someone can record encrypted traffic today and store it until they find a way to break it, so traffic that has to stay private for years needs post-quantum encryption now. Authentication is different. Breaking it in the future doesn't expose conversations that have already happened.

## What is established

- The advisory tells NSS operators to move now, in six ordered actions.
- The government says findings were disclosed and does not assess them as an immediate and widespread threat.
- CNSA 1.0 (CNSSP 15, October 2016) already required P-384 for ECDH and ECDSA and a 3072-bit minimum for RSA and DH. P-256 and EdDSA were already outside it.
- The advisory permits RFC 10024 hybrids where a hybrid is needed, which reverses the NSA's earlier anti-hybrid position.
- NCSC assesses the Anthropic lattice result as a significant theoretical advance with no impact on deployed ML-KEM or ML-DSA.
- Cloudflare states the same, with numbers: the attack needs billions of logical qubits against thousands available today, and would be orders of magnitude slower than the best classical attacks.
- Cloudflare moved its own full-PQ target from 2029 to 2027 within a day of the advisory.

## What is interpretation, not fact

- **That the disclosure targets 256-bit elliptic curves.** Argued most prominently by [Filippo Valsorda](https://words.filippo.io/nsa-advisory/) from the exclusion pattern. It is not stated in any government document, and NCSC's description points at lattice schemes instead. Attribute it, and note the tension, if you use it.
- **That "no immediate and widespread threat" implies a real but costly attack.** Valsorda's reading: the two words are separate claims, and an attack can be practical for whoever can afford it while remaining too expensive to spread. Reasonable and useful, but it is a reading of a sentence, not a finding in the document.
- **That WireGuard should be protected with a pre-shared key.** The mechanism is documented; the recommendation to set one is this skill's judgment about relative risk, not a statement from any of the sources above.
- **That the advisory responds to the Anthropic papers.** The timing and the joint statement's wording are consistent with it, but no document says so.
- **That RSA and P-384 are interim rather than durable answers.** True cryptographically — neither is post-quantum — but the advisory does not say so in those terms; it names RSA 3K and P-384 as the base for roots.

## What is unknown

- Which algorithm or parameter set the ONCD/NSA/CISA disclosure concerns. The joint statement does not name one.
- Whether the ONCD disclosure and the Anthropic papers are the same finding.
- The attack's cost and whether any variant is practical today. NCSC and CIRG both assess it as far out of reach.
- Whether any deployed system is affected in a way a configuration change cannot address.

No published document supports the claim that a specific named curve has been broken. Do not make that claim.

## Three traps worth naming

**The ECC misreading.** The advisory's exclusion list is CNSA conformance, unchanged since 2016, and the publicly described research concerns lattice schemes. Reading the advisory as an announcement that 256-bit curves fell is unsupported twice over.

**The hybrid contradiction.** `X25519MLKEM768` contains X25519, a curve the same advisory says to inventory as unapproved. That is not an error: a hybrid is secure if either half holds. Whether a given deployment may use it depends on its authorization profile, which RFC 10024 does not decide.

**Scope drift.** The advisory is addressed to National Security Systems and uses CNSA 2.0 parameters. It is not a universal standard. NIST guidance, the UK's 2031/2035 timelines, your regulator, and your vendor's roadmap are separate questions with separate answers.
