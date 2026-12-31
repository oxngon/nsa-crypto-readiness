# Sources and what remains unknown

Read this before attributing a claim to any document below. Quotes are verbatim; anything in your own words is marked as interpretation.

## Timeline

- **22 June 2026** — Executive Order 14412, "Securing the Nation Against Advanced Cryptographic Attacks," is signed. Federal high-value assets and high-impact systems: PQC key establishment by 31 December 2030, digital signatures by 31 December 2031.
- **16 November 2026** — Anthropic shares results with members of the Cryptography Incident Review Group (CIRG) before publication, per CIRG's own assessment.
- **30 November 2026** — Anthropic publishes four papers on lattices, described by Anthropic as found by an internal AI model. One presents a quantum algorithm attacking module-lattice problems faster than previously known methods as one dimension grows.
- **1 December 2026** — NCSC publishes its statement. ONCD, NSA and CISA publish the joint statement. NSA publishes its advisory and press release.
- **2 December 2026** — Vendor joint statement published.
- **5 December 2026** — Anthropic and OpenAI publish a joint statement confirming that each lab separately found weaknesses in deployed internet cryptography while testing unreleased models. See below.
- **3 December 2026** — Justin Drake (Ethereum Foundation) posts that secp256k1 "can no longer be considered unconditionally safe" and that BLS12-381 and BN254 are "even more exposed." He labels his own attack-runtime figures speculative. Quoted below.
- **6 December 2026** — The Ethereum Foundation publishes a security warning: BN254 "should now be treated as insecure, including against classical, non-quantum attackers," with withdrawal advice for Tornado Cash users. See below.
- **23 December 2026** — NIST publishes its Cryptographic Algorithm Transitions project page.
- **30 December 2026** — ODNI, ONCD, NSA, CISA and NIST publish a follow-up joint statement naming the algorithms to migrate; the same day NIST updates the transition page with dated deprecations. See below.

## The documents

| Source | What it supports |
| --- | --- |
| [USG follow-up joint statement on post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) (30 December 2026) | Names the algorithms to migrate on an accelerated timeline, tiers the most vulnerable for immediate mitigation, and states the priority factors. Quoted below. |
| [NIST Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions) (created 23 December 2026, updated 30 December 2026) | Dated deprecations and disallowances; supersedes SP 800-131A and NIST IR 8547. Quoted below. |
| [Executive Order 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) (22 June 2026) | The federal migration clock: PQC key establishment for high-value assets and high-impact systems by 31 December 2030, signatures by 31 December 2031. |
| [NSA advisory: Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) (PP-26-4956) | Six ordered actions, addressed to NSS owners, operators and vendors, framed as part of Executive Order 14412. Sets no new dates and withdraws no algorithm. |
| [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) | The public framing: "immediately accelerate the transition to post-quantum cryptography." |
| [ONCD / NSA / CISA joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) | Confirms a disclosure by SI companies, and states the assessment that recent AI advances "do not present an immediate and widespread threat" to that cryptography. Does not identify the affected algorithm. |
| [Vendor joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) | Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle endorse accelerating migration to the NIST PQC standards. It endorses migration; it does not identify a broken algorithm or attest to coverage in any product. |
| [Anthropic and OpenAI joint statement](https://www.anthropic.com/news/joint-statement-cryptography) (5 December 2026) | The labs state on the record that they separately found weaknesses in deployed cryptography, that the flaws are mathematical and pre-existing, that NIST's PQC standards are unaffected, and that their methods will not be published. Quoted below. |
| [A security warning about the BN254 curve](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) (Ethereum Foundation, 6 December 2026) | The first institutional advisory naming a specific curve as insecure against classical attackers, with named affected systems and user instructions. Quoted below. |
| [Justin Drake on secp256k1](https://x.com/drakefjustin/status/2128545577956782355) (3 December 2026) | A named researcher's assessment that secp256k1 is no longer unconditionally safe and that pairing curves are more exposed. Explicitly labels the runtime estimates speculative. Quoted below. |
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

## What the 30 December follow-up says

On the assessment:

> As noted in our recent Joint Statement, the US Government has determined that mathematical discoveries by US frontier SI labs have revealed novel findings that pose a risk to some traditional public key cryptography. Our assessment has not changed, and this call for accelerated Post-Quantum Cryptographic (PQC) migration should be treated with an increased sense of urgency and prioritization.

On the list:

> We are advising that the following cryptographic algorithms should be migrated to PQC on an accelerated timeline to ensure the security of sensitive information:
>
> - DSA (Digital Signature Algorithm)
> - Deprecated Diffie-Hellman groups (such as IKE groups 22, 23 and 24)
> - Elliptic Curve Pairing-based cryptography
> - Cryptography based on Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)

On the tiering:

> Of the above, DSA, the deprecated Diffie-Hellman groups, and pairing-based cryptography are the most vulnerable and should be mitigated immediately by configuring or updating to approved cryptography, implementing other compensating controls which eliminate exposure to adversary attack, and/or adding layers of protection until full configuration or updates can be implemented.

> Elliptic curve cryptography should be quickly transitioned in accordance with NSA's CSA and guidance from NIST and CISA.

On prioritisation:

> High-value assets and related systems should be prioritized over other assets, assuming algorithms and exposure are the same.

> Along with algorithm brittleness and system value, prioritization should account for confidentiality risks to long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to adversarial attack (e.g., internet-facing versus internal system), and time to transition.

On the interim step:

> Where needed as an interim step, industry should migrate to algorithms that remain approved in NIST's revised cryptographic algorithm guidelines. National security systems owners should migrate to Commercial National Security Algorithm (CNSA) 2.0, or CNSA 1.0 until the 2.0 algorithm implementations are possible in your environment.

It names no attack, cost, or evidence of exploitation, and it does not say the assessment changed — it says the urgency did.

## What NIST's transition page says

From the Cryptographic Algorithm Transitions overview, "Last Updated: December 30, 2026":

> NIST approves cryptographic algorithms, key sizes and other parameters for specific uses, and sets the dates when an approval ends. ... The statuses and dates on this page supersede the transition guidelines in SP 800-131A and NIST IR 8547.

> Continued progress toward a cryptanalytically relevant quantum computer, along with cryptanalytic advances recently disclosed by U.S. frontier SI labs that affect traditional public-key algorithms, has made the migration to post-quantum cryptography (PQC) more urgent. ... NIST has assessed the recent research and remains confident in the security of its PQC standards.

> **Now:** elliptic-curve cryptography on curves smaller than 384 bits, including P-256 and Ed25519, is deprecated. NIST recommends migrating off these curves now. Finite-field Diffie-Hellman and MQV with FIPS 186-type parameters are disallowed.
>
> **After December 31, 2027:** those elliptic curves are disallowed. The only exception is legacy use: verifying signatures and recomputing keys for information that is already protected.
>
> **After December 31, 2028:** other quantum-vulnerable public-key algorithms, such as RSA and elliptic-curve cryptography on P-384 and larger curves, are deprecated.
>
> **After December 31, 2032:** quantum-vulnerable public-key algorithms are planned to be generally disallowed.

## What NCSC actually says

> While this is significant theoretical work, it does not represent a threat to the standardised and deployed lattice-based post-quantum cryptography algorithms ML-KEM and ML-DSA. The research presents a theoretical quantum attack, but the resources needed to turn this into a practical cryptographic attack are enormous and far beyond the capabilities of any realistic future computer.

> Our advice to organisations remains unchanged.

Note what this establishes: the research *as the NCSC describes it on 1 December* concerns **the PQC standards themselves**, not elliptic-curve cryptography — it is a quantum attack on lattice problems, assessed as impractical. The 5 December statement later confirms a separate, undisclosed finding that is not the lattice work, so this passage should not be read as ruling out an elliptic-curve finding.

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

## What Anthropic and OpenAI say

The whole technical content of the statement is three sentences:

> In recent months, while testing unreleased models, researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet.

> The weaknesses are in the underlying mathematics and have always existed. These findings do not affect NIST's post-quantum standards and they aren't an immediate threat to the public.

> These weaknesses are also unrelated to Anthropic's recent papers on lattice cryptography.

On disclosure and timing:

> We have restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines.

> Anthropic and OpenAI are aggressively bringing forward the migration of our own systems from several years out to the first half of 2027, with critical systems finishing migration earlier.

What this establishes and what it does not. It establishes that a finding exists, that two labs reached it independently, that it is a pre-existing flaw in deployed mathematics rather than a new deployment error or an AI-introduced backdoor, and that it is distinct from the lattice papers. It does **not** name an algorithm, a curve, a parameter set, an attack cost, or an affected product, and the labs state that they will not publish those details. The statement is therefore decision-relevant, not technically verifiable: it closes the option of waiting for a paper.

## What the Ethereum Foundation says

The Foundation's warning is short and operational:

> BN254 should now be treated as insecure, including against classical, non-quantum attackers.

> Tornado Cash users are recommended to calmly withdraw their funds in the coming weeks. Do not panic and do not rush: withdrawal is one transaction per deposit.

> Rollups, bridges and applications using BN254 proofs, on any chain, should re-examine their defence in depth. Most Ethereum applications remain unaffected.

> Ethereum L1 is not at risk. ETH and tokens in normal accounts don't depend on BN254, so no action is needed.

The warning gives no attack, cost, or evidence of exploitation. It names BN254, Tornado Cash, and by implication RAILGUN, Privacy Pools, and any rollup or bridge verifying BN254 proofs.

Why BN254 first: it was already the thinnest margin in the stack. EIP-2537, written when Ethereum added a second curve, states that the BN254 operations "only provide 80 bits of security" against "120+ bits" for its replacement. BN254 is also pairing-friendly, with embedding degree 12, so its security rests on discrete log in a large extension field — the target of index-calculus attacks, not generic Pollard rho.

Justin Drake's 3 December post, quoted:

> The industry's cherished secp256k1 can no longer be considered unconditionally safe. Frontier mathematical superintelligence has found an improved classical attack on elliptic curve discrete log. No quantum computer required. BLS12-381 and BN254, with their additional pairing structure, are even more exposed.

> Unfortunately the attack runtime is not public. Full disclosure: this paragraph is me making speculative best guesses. It could be a 2^{n/3} attack, a weak L_{1/2} subexponential attack, or something else entirely.

> secp256k1 has no security margin beyond 128 bits, so even a 2^{n/3} attack could degrade security to ~85 bits.

> If you hold less than $10M in assets, no action is currently required. Sit tight, and do not fall for scams.

> cracking a single key went from physically impossible to merely extremely economically costly. It is now a game of incentives, with the largest and juiciest targets most at risk.

> Binance, with hundreds of billions of dollars in two exposed BTC addresses, should migrate ASAP.

He advocates migrating "within weeks, e.g. 8-12 weeks," on the reasoning that open-weight models trail unreleased frontier models by months.

Read the epistemics carefully. The BN254 warning is an institutional instruction. The `2^{n/3}` exponent and the 85-bit figure are Drake's own words, and he calls them "speculative best guesses" in the same post. Treat the first as a fact about what the Foundation published; treat the second as a well-placed estimate, not a result.

## What is established

- The advisory tells NSS operators to move now, in six ordered actions.
- The government says findings were disclosed and does not assess them as an immediate and widespread threat.
- CNSA 1.0 (CNSSP 15, October 2016) already required P-384 for ECDH and ECDSA and a 3072-bit minimum for RSA and DH. P-256 and EdDSA were already outside it.
- The advisory permits RFC 10024 hybrids where a hybrid is needed, which reverses the NSA's earlier anti-hybrid position.
- NCSC assesses the Anthropic lattice result as a significant theoretical advance with no impact on deployed ML-KEM or ML-DSA.
- Cloudflare states the same, with numbers: the attack needs billions of logical qubits against thousands available today, and would be orders of magnitude slower than the best classical attacks.
- Cloudflare moved its own full-PQ target from 2029 to 2027 within a day of the advisory.
- Anthropic and OpenAI confirm, on the record, that they independently found weaknesses in deployed internet cryptography, and that the flaws are in mathematics that "have always existed."
- The labs state these findings do not affect the NIST PQC standards, and that they are unrelated to the November lattice papers.
- Both labs are moving their own migration to the first half of 2027, with critical systems earlier.
- The labs state they will not publish their methods or discovery timelines.
- The Ethereum Foundation states, on 6 December, that BN254 "should now be treated as insecure, including against classical, non-quantum attackers," that Ethereum L1 and ordinary wallets are unaffected, and that Tornado Cash users should withdraw over the coming weeks.
- The Foundation names rollups, bridges and SNARK applications using BN254 proofs as needing to re-examine their defence in depth. No exploit, loss, or forged proof is reported.
- Justin Drake states that secp256k1 "can no longer be considered unconditionally safe" and that BLS12-381 and BN254 are "even more exposed" due to pairing structure.
- BN254 already carried a documented 80-bit security estimate in EIP-2537, against 120+ bits for its replacement. It was the thinnest margin in Ethereum's stack before this week.
- The attack is described as classical, requiring no quantum computer.
- The 30 December follow-up names DSA, deprecated DH groups (IKE 22, 23 and 24), pairing-based cryptography and prime-field curves other than P-384/P-521 — including P-256 and Ed25519 — for accelerated migration, and tiers DSA, deprecated DH and pairing-based as most vulnerable for immediate mitigation.
- The same day, NIST's transition page deprecated P-256 and Ed25519, disallowed them after 31 December 2027, deprecated RSA and P-384-and-larger after 31 December 2028, and planned general disallowance after 31 December 2032.
- The 30 December statement states the assessment "has not changed" and that the urgency did.
- Executive Order 14412 (22 June 2026) sets 31 December 2030 for PQC key establishment and 31 December 2031 for digital signatures on federal high-value assets and high-impact systems.

## What is interpretation, not fact

- **The magnitude of the attack.** Drake's `2^{n/3}` framing and the ~85-bit figure for secp256k1 are his own, and he labels them "speculative best guesses" in the same post. Valsorda's earlier reading of the exclusion pattern pointed the same way. The curve class is no longer in doubt; the exponent still is.
- **That the same attack explains the advisory.** Now well supported — the Foundation names a curve class and the labs describe a pre-existing mathematical weakness — but no document connects the two formally, and the labs will not publish the method.
- **That the disclosure targets 256-bit elliptic curves.** Originally argued by [Filippo Valsorda](https://words.filippo.io/nsa-advisory/) from the exclusion pattern, and now effectively corroborated by the Foundation's BN254 warning and Drake's statement. The pairing-curve emphasis (BN254, BLS12-381) is a refinement, not the original claim.
- **That "no immediate and widespread threat" implies a real but costly attack.** Valsorda's reading: the two words are separate claims, and an attack can be practical for whoever can afford it while remaining too expensive to spread. Reasonable and useful, but it is a reading of a sentence, not a finding in the document.
- **That WireGuard should be protected with a pre-shared key.** The mechanism is documented; the recommendation to set one is this skill's judgment about relative risk, not a statement from any of the sources above.
- **That the advisory responds to the Anthropic papers.** The timing and the joint statement's wording are consistent with it, but no document says so.
- **That RSA and P-384 are interim rather than durable answers.** True cryptographically — neither is post-quantum — but the advisory does not say so in those terms; it names RSA 3K and P-384 as the base for roots.

## What is unknown

- The algorithm itself. The labs say the methods will not be published; nobody has posted a cost model with a derivation.
- The attack's cost and runtime. Drake says the runtime is "not public" and his figures are guesses. No benchmark, no challenge key solved in public.
- Whether any key has actually been recovered, or any proof forged. As of 6 December, no exploit or loss has been reported.
- Whether the two labs found the same weakness or two different ones. "Separately" says independent discovery, not identical result.
- Whether the effect on pairing curves is the same mechanism as the effect on generic 256-bit curves, or a second, related result.
- The 30 December follow-up names algorithms but still gives no attack, cost, or evidence of exploitation, and does not say which finding produced the list.

Answered since the first version of this file: the ONCD disclosure and the Anthropic lattice papers are **not** the same finding. The labs say so directly.

Answered on 6 December: one curve has been publicly named. BN254 is declared insecure against classical attackers by its main institutional user. That is a statement about a curve, not about a recovered key — no attack, cost, or exploitation has been published. Do not upgrade it into "ECC is broken" or "Bitcoin is broken."

## Three traps worth naming

**The flat-ECC trap.** The correction has flipped. Until 5 December the error was assuming elliptic curves were targeted; since 6 December the error is assuming all elliptic curves are equally affected. They are not. BN254 was already at ~80 bits per EIP-2537 and is now declared insecure; secp256k1 is at ~85 bits under Drake's estimate and is not; Ethereum L1 and ordinary wallets need no action while Tornado Cash users are told to withdraw. Revise risk per curve and per margin, not per family. The same trap has a second jaw: RSA is not implicated at all, so this is not a general public-key break.

**The "no new dates" trap.** "The advisory sets no dates and withdraws no algorithm" was true on 1 December and is stale after 30 December. NIST's transition page now carries dates, and the follow-up names the same algorithms the CNSA inventory step only asked you to look for. Date every claim about deadlines.

**The hybrid contradiction.** `X25519MLKEM768` contains X25519, a curve the same advisory says to inventory as unapproved. That is not an error: a hybrid is secure if either half holds. Whether a given deployment may use it depends on its authorization profile, which RFC 10024 does not decide.

**Scope drift.** The advisory is addressed to National Security Systems and uses CNSA 2.0 parameters. It is not a universal standard. NIST guidance, the UK's 2031/2035 timelines, your regulator, and your vendor's roadmap are separate questions with separate answers.
