---
name: nsa-crypto-readiness
description: Audit where cryptography protects your data, access and holdings, then plan a post-quantum migration and verify it. Use for TLS, SSH, certificates, code signing, key recovery, laptops and phones, home networks, cloud accounts, CI/CD, or crypto wallets.
license: MIT
---

# NSA Crypto Readiness

On 1–2 December 2026 the NSA told National Security Systems operators to accelerate the move to post-quantum cryptography "immediately." The same week, ONCD, NSA and CISA published a joint statement reporting that frontier AI companies had disclosed findings affecting "some cryptography currently in use." Eight large technology vendors separately endorsed faster migration to the NIST post-quantum standards.

On 30 December 2026 ODNI, ONCD, NSA, CISA and NIST followed up with a statement that names the algorithms and asks for them to move on an accelerated timeline: DSA, deprecated Diffie-Hellman groups (IKE groups 22, 23 and 24), elliptic-curve pairing-based cryptography, and prime-field elliptic curves other than P-384 or P-521 — explicitly including ECDH P-256, ECDSA P-256 and Ed25519. It treats DSA, deprecated DH and pairing-based as the most vulnerable, to be mitigated immediately, and the elliptic-curve set as to be transitioned quickly. The same day NIST published dates: P-256 and Ed25519 are deprecated now and disallowed after 31 December 2027; RSA and P-384-and-larger curves are deprecated after 31 December 2028; all quantum-vulnerable public-key algorithms are planned to be generally disallowed after 31 December 2032.

This skill finds where cryptography protects your data, access and holdings, decides what to change, and checks that the change worked. It applies to one laptop or a production estate.

Read [references/sources.md](references/sources.md) before making claims about affected algorithms, deadlines, or scope. It quotes the primary documents, separates what they say from what has been inferred, and lists what remains unknown.

## What changed, and what did not

Advice to migrate now, and an assessment that the reported findings pose no immediate and widespread threat, are compatible — but read that qualifier as two words, not one. **Immediate** and **widespread** are separate claims. An attack can be practical for whoever can afford to run it while remaining far too expensive to be widespread, and the cost of running it is the part that falls over time. That reading makes the schedule credible without requiring a defeated curve.

The two statements answer different questions: how long a migration takes, and whether an attack exists today. Both hold, and the migration advice does not depend on the threat being real yet.

On 5 December 2026, Anthropic and OpenAI confirmed on the record that each found weaknesses in deployed cryptography separately, that the flaws are in mathematics which "have always existed", that NIST's post-quantum standards are unaffected, and that they will not publish their methods or discovery timelines. On 6 December the Ethereum Foundation went further and named a curve: BN254 "should now be treated as insecure, including against classical, non-quantum attackers." No attack, cost, or exploitation has been published, and the labs say the method will not be. Plan on the details never arriving: the usable signals are named curves, the deadlines, and what vendors ship.

The advisory's inventory step says what to check for:

> Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).

That is a conformance check against the CNSA suites. CNSA 1.0 has required P-384 and excluded EdDSA since October 2016, and P-256 was already outside it. The 1 December advisory set no new dates and withdrew no algorithm. The 30 December follow-up and NIST's transition page now name the same set as migration targets and put dates on them — so read the CNSA framing as background and the 30 December list as the instruction.

What is genuinely new: the urgency and executive-order framing, the instruction to use RFC 10024 where a hybrid key exchange is needed, a step on re-signing software and firmware, and — since 30 December — a named list of algorithms with NIST dates attached.

The schedule has also moved. Cloudflare announced it would be fully post-quantum by 2029, then brought that date forward to 2027 within a day of the advisory, with dated milestones and a requirement that critical vendors use post-quantum cryptography. Anthropic and OpenAI state they are moving their own migration from several years out to the first half of 2027, with critical systems earlier. Justin Drake advocates custodians migrate "within weeks, e.g. 8-12 weeks," on the reasoning that open-weight models trail frontier models by months. The migration is being resourced and scheduled whether or not the threat is understood.

### Curve margins are not uniform

The single most common error now is treating "elliptic curves are affected" as one fact. It is a family of facts with very different margins:

- **BN254** — declared insecure. Already at roughly 80 bits per EIP-2537 before this week. Pairing-friendly, so it also carries extension-field exposure. This is the one with an active instruction attached.
- **BLS12-381** — pairing structure, described as "even more exposed" by Drake. No institutional instruction yet; treat as next in line.
- **secp256k1** — no margin beyond 128 bits; ~85 bits under Drake's own *speculative* estimate. Expensive, not free. Ordinary wallets are not being told to act.
- **P-256 / Curve25519** — 256-bit generic curves, same class of exposure, same order of cost. On 30 December the USG named P-256 and Ed25519 for accelerated migration, and NIST deprecated both with disallowance after 31 December 2027.
- **RSA** — not implicated by any published account.

Do not average these into "crypto is broken," and do not let the loudest curve set the advice for the quiet ones.

So:

- BN254-dependent systems are the actionable case today. Everything else is a margin question, not an incident.
- For anything you operate, ask one question first: does it verify BN254 (alt_bn128) proofs? If yes, proof validity is no longer a security boundary, and the fix is migration, not monitoring.
- The deadline is real even though the threat is not fully characterised. Those are separate conclusions; plan for the first and do not assume the second.
- The response to an undisclosed risk is not to guess at it. It is to shorten the list of places where you would be blind if it turned out to be true.

### The 30 December follow-up: named algorithms and dates

The follow-up statement is the first USG document in this sequence to name algorithms rather than a class. Migrate these on an accelerated timeline:

- DSA
- Deprecated Diffie-Hellman groups (IKE groups 22, 23 and 24)
- Elliptic-curve pairing-based cryptography
- Prime-field elliptic curves other than P-384 or P-521 — explicitly including ECDH P-256, ECDSA P-256 and Ed25519

It tiers them. DSA, the deprecated DH groups and pairing-based cryptography "are the most vulnerable and should be mitigated immediately" — configure or update to approved cryptography, apply compensating controls that eliminate the exposure, or add layers of protection until the update lands. Elliptic-curve cryptography "should be quickly transitioned", per NSA's CSA and NIST/CISA guidance.

Prioritisation, when algorithms and exposure are equal: high-value assets first; then confidentiality risk to long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to adversarial attack (internet-facing before internal), and time to transition.

Interim targets: NIST's revised algorithm guidance for industry; CNSA 2.0 for National Security Systems, or CNSA 1.0 until CNSA 2.0 can be implemented in the environment.

NIST's Cryptographic Algorithm Transitions page (updated 30 December 2026; supersedes SP 800-131A and IR 8547) puts dates on the same set:

| From | Status |
| --- | --- |
| Now | ECC on curves smaller than 384 bits — including P-256 and Ed25519 — deprecated; NIST recommends migrating off them now. Finite-field DH and MQV with FIPS 186-type parameters disallowed. |
| After 31 December 2027 | Those curves disallowed, except legacy use: verifying signatures and recomputing keys for information already protected. |
| After 31 December 2028 | Other quantum-vulnerable public-key algorithms, including RSA and ECC on P-384 and larger curves, deprecated. |
| After 31 December 2032 | Quantum-vulnerable public-key algorithms planned to be generally disallowed. |

Read the dates as NIST's, not as the NSA's: the advisory itself still sets no dates, and NSS answers to CNSA 2.0's schedule. The two are compatible, and the NIST dates are the earliest concrete deadlines published for anyone outside NSS. Executive Order 14412 (22 June 2026) is where the federal clock comes from: PQC key establishment for high-value assets and high-impact systems by 31 December 2030, digital signatures by 31 December 2031.

## 1. Set the scope

Ask, and wait for answers:

- Which devices, accounts, networks, repositories and services are in scope, and who owns each.
- What must stay secret, and for how long. This number drives the ordering.
- What must stay trustworthy — certificates, update channels, signing roots.
- What cannot go offline, and how access is recovered if a change goes wrong.
- Whether compromise is already suspected. If so, stop and use the incident path at the end of this file.

Offer a first pass on the most valuable assets before a deep review. Mark unknowns as unknown; do not fill gaps with plausible guesses.

## 2. Inventory by function

Key establishment, authentication, encryption at rest, and recovery are four separate problems. A migration that fixes one often leaves the other three untouched. Record each separately.

| Surface | Record | Check |
| --- | --- | --- |
| TLS / mTLS | Negotiated group per leg: browser → CDN, CDN → origin, internal, outbound APIs. Keep the key exchange separate from the certificate that authenticates the peer. | See *Reading a TLS result* below. A forced-group test shows what a server accepts, not what the application uses. |
| SSH | Negotiated key exchange, host authentication, user authentication, and the type of every key in use. Keep key agreement and signatures in separate columns — see *Key establishment and signatures* below. | Prefer evidence you already have: an approved existing connection, or sanitized operator logs. `ssh -v host` performs a real login and can trip lockout or rate limiting. Where a login is authorized, `ssh -v host 2>&1 \| grep 'kex: algorithm'` reports what negotiated. `ssh -Q kex` and `ssh -V` report local capability only; `sshd -T` as root reports server config, not negotiation. `ssh-keygen -lf ~/.ssh/*.pub` lists key types. |
| Tokens and assertions | Signing algorithm for JWTs, OAuth/OIDC tokens, session cookies, and any bearer credential: `ES256`/`P-256`, `RS256`/RSA, or a PQ scheme. Record where verification happens and how long a token stays valid. | Read the `alg` header, not the library default. A long-lived `ES256` token is a signing surface distinct from the TLS session that carried it — see *Key establishment and signatures* below for why that ranks lower than key exchange. |
| VPN and tunnels | Which side terminates the tunnel, what it uses for key agreement, and whether a pre-shared key is in play. | Ordinary forwarded browser TLS does not depend on the tunnel's crypto. A tunnel matters when it carries traffic you would not want recorded. See *WireGuard and tunnels* below. |
| Certificates and PKI | Roots, intermediates, leaf key types, enrollment and rotation automation, pinned or embedded trust, and how long old artifacts must stay verifiable. | `openssl x509 -noout -text` for key type and signature algorithm. Replacing a leaf does not migrate a trust chain. |
| Code and firmware signing | Who can publish, what clients verify, and how long old signatures must validate. | Static review of CI config and release settings. This is the step most likely to require hardware replacement. |
| At rest and backups | Symmetric bulk encryption is not the risk; public-key key wrapping and recovery envelopes are. | Locate rewrap paths. Do not export keys. A timestamp is not proof of recoverability — restore one harmless sample. |
| Accounts and identity | Primary email, password manager, device account, carrier, registrar, cloud console, KMS. | Recovery dependencies matter more than login strength. |
| Endpoints | OS and app versions, disk encryption, update ownership. | `sw_vers`, `fdesetup status` on macOS. Ask the owner to confirm recovery material privately. |
| Network gear | Model, hardware revision, firmware, who patches it, and whether it terminates any VPN. | Ordinary forwarded browser TLS does not depend on router crypto. A router matters when it terminates a tunnel. |
| Wallets and custody | Custody type only: hardware, software, multisig, exchange, or institutional. Which party controls recovery and withdrawals. | No addresses, holdings, seed phrases, or keys are needed. Check the chain's own upgrade notices, not the wallet vendor's marketing. |

### SNARK verification and BN254

If anything in scope verifies zero-knowledge proofs on-chain or off-chain, check the curve before anything else. Grep for `alt_bn128`, `bn254`, `0x06`, `0x07`, `0x08` (the EIP-196/197 precompile addresses), `groth16`, `snarkjs`, and your verifier contract addresses.

If BN254 is in use:

- Treat a valid proof as unauthenticated input. The security model that says "only someone who knows the witness can produce this proof" is the thing that is reported broken.
- The exposure is not theft of a key; it is **forged authorisation**. In a privacy pool that means withdrawing someone else's deposit. In a bridge or rollup it means proving a state transition that did not happen.
- Migration targets, in order: a curve not on the affected list, then hash-based signatures where the design allows. Drake says hash-based support in contracts and wallets is months away, not days.
- For a pool holding user funds, the operational answer is withdrawal, not an upgrade — and it should be calm and one deposit at a time, as the Foundation advises.

Do not extend this finding to ordinary wallet keys. Ethereum L1, ETH, ERC-20 balances, and Bitcoin keys do not depend on BN254.

### Reading a TLS result

Three separate questions, answered separately.

1. **Can the local stack offer the group?** `openssl s_client -connect host:443 -servername host -tls1_3 -groups X25519MLKEM768`. `group 'X25519MLKEM768' cannot be set` means the local library lacks it. That says nothing about the server.
2. **Does the server accept it?** `sslv3 alert handshake failure` with `alert number 40` means the server rejected the group. DNS failure, timeout and connection refused are neither of these and must not be recorded as capability. An mTLS endpoint may also demand a client certificate before it negotiates.
3. **What does the application negotiate by default?** A forced-group test proves acceptance, not deployment. Confirm with the application's own diagnostics, approved endpoint telemetry, or a client that logs its negotiated group. Compare the TLS version as well as the group; a cipher suite name alone establishes nothing.

Certificate validation is a fourth, independent check. `s_client` continues past verification errors unless told to stop, and prints `Verify return code` at the end. Read that code and treat any non-zero value as a failed check rather than a successful connection. Add `-verify_return_error` when the handshake should abort on failure.

**Report the negotiated group, not the offered one.** The server chooses. Several large endpoints select `SecP256r1MLKEM768` even when the client offers `X25519MLKEM768` first, so "we send X25519MLKEM768" and "we get X25519MLKEM768" are different statements. Both are RFC 10024 hybrids and both carry the harvest-now-decrypt-later property, so either result is a pass — but a finding that names the wrong group is a finding nobody can reproduce.

### Deploying PQ TLS has a middlebox cost

Enabling a hybrid key exchange is not free, and the cost lands on network inspection gear rather than on the endpoints.

A classical ClientHello is a few hundred bytes. Adding an `X25519MLKEM768` key share grows it past the TCP MSS: the ML-KEM-768 public key alone is 1,184 bytes, the hybrid key share is about 1,267 bytes, and the full ClientHello reaches roughly 1,700. It no longer fits one TCP segment, so the client splits it, and the second segment carries no TLS header because it continues the first record.

Middleboxes rarely see a split ClientHello, so their reassembly logic is untested. Two failure modes follow, and they point in opposite directions:

- **Fail-open.** A parser that hits the segment boundary mid-field, or that gives up on an incomplete record, may allow the connection without ever reading the server name. This is how some blocked sites became reachable in Turkey at roughly a 5% rate, varying by ISP — an accidental bug in the censor's gear, not a workaround to rely on.
- **Fail-closed.** A device that cannot reassemble, or does not recognise the group codepoint, resets or drops the connection — including to sites nobody is blocking. This is the mode that causes incidents.

Symptoms of the second mode: a handshake that hangs and then times out with no error, on a path that worked before, from a client that started sending a larger ClientHello. Go 1.24+, Chrome 124+, and current Firefox all offer the hybrid group by default, so the change can arrive from a routine runtime upgrade with nothing altered in your own configuration.

Diagnosis and escape hatch:

- Capture the ClientHello and check whether it exceeds one segment. Compare against a client sending classical-only.
- If a middlebox is at fault, `-groups X25519` returns the handshake to classical size as a stopgap while the device or the path is fixed. Treat it as temporary and record the owner, because it removes the post-quantum property you were trying to gain.
- Check path MTU as well. A ClientHello over 1,500 bytes does not by itself prove fragmentation, and a black-holed path shows the same symptom.

This is not a reason to avoid PQ key exchange. It is a reason to pilot it on a representative client matrix before a fleet-wide rollout, and to know what a failure looks like when it arrives.

### Key establishment and signatures are not the same risk

SSH does two independent cryptographic jobs, and they fail differently. Rank them separately.

**Key establishment** produces the session key. Traffic captured today can be decrypted later if the exchange breaks. This is the only part of SSH where harvest-now-decrypt-later applies.

**Signatures** — host keys and user authentication keys — prove an identity at the moment of use. Breaking a signature algorithm later does not reveal any past session, because the session key came from the key exchange. What it enables is *future* impersonation: forging a host key for a man-in-the-middle, or a user key to log in.

The practical consequence: a weak key agreement is retroactive exposure and belongs at the front of the queue; a weak signing key is forward-looking and can be scheduled with the rest of the trust-anchor work. Report them separately, or a reader will rotate signing keys for a problem they do not have while leaving a harvestable exchange untouched.

Two further notes:

- `sntrup761x25519-sha512` is a hybrid and is what OpenSSH offers first by default. Confirm the negotiated value rather than assuming it.
- `WarnWeakCrypto` in OpenSSH 10.6 covers key agreement only. It will stay silent about a non-post-quantum signing key, so do not read a clean log as coverage of both halves.
- Ed25519 is named in the 30 December list. The first post-quantum SSH signature key type is `ssh-mldsa44-ed25519` (OpenSSH 10.6). Where the distro does not ship it yet, record the trigger and a recheck date; do not rotate to P-384 or RSA-3072 as an interim, because that changes every trust anchor for little gain.

### WireGuard and tunnels

WireGuard has a fixed cipher suite and no negotiation. Its key exchange is `Noise_IK` over Curve25519, with ChaCha20-Poly1305 and BLAKE2s. There is no group list, no cipher suite list, and no way to offer a hybrid through configuration — a fact worth stating plainly, because every other protocol in this audit can be upgraded by changing what it offers and this one cannot.

**Why it matters.** The handshake is ephemeral-static ECDH, so a recorded session is recoverable later by anyone who can compute that ECDH from the recorded public keys. Forward secrecy protects you against a stolen private key; it does not protect you against the curve itself weakening. A tunnel carrying traffic with a long confidentiality lifetime is therefore a harvest-now-decrypt-later surface, on the same footing as TLS.

**The pre-shared key is the practical hedge.** WireGuard mixes an optional 32-byte PSK into the handshake. With one set, an attacker needs both the curve break and the PSK, so a Curve25519 failure alone does not expose recorded traffic. It is symmetric, so it does not degrade the way public-key operations do. Set it where you control both ends.

- Check whether one is configured without printing it: `wg show <interface>` reports `preshared key: (hidden)` when set, and omits the line when not. Never dump the value.
- Distribution is the hard part. A PSK pasted once and never rotated is a static secret protecting years of traffic; if it leaks, every session under it is exposed.
- **Rosenpass** solves that specifically: a separate daemon performs a post-quantum key exchange — Classic McEliece for static keys, Kyber for ephemeral — and feeds the resulting key to WireGuard as the PSK, renegotiated every two minutes. The result is hybrid, and it is the only deployed path to post-quantum WireGuard without replacing the protocol. Note it uses Kyber from the NIST competition rather than finalised ML-KEM, and that public keys are large because of McEliece.

**If the tunnel terminates at a router or appliance**, the vendor controls the upgrade and the answer is a firmware question, not a config question. Record the model and firmware version and assign an owner; do not assume a consumer router will ever receive a post-quantum handshake.

For other tunnel protocols the same test applies: does it negotiate a group, and can that list be changed? If the answer is no and the vendor has no PQ roadmap, that is a finding.

### Tokens and assertions

A JWT is signed, not encrypted. `ES256` means ECDSA over P-256 with SHA-256, so a token is a signature surface and belongs in the same column as SSH host keys — forward-looking, not harvestable.

The exposure is duration. A session token valid for fifteen minutes is a small problem; a service credential valid for a year, or a refresh token with no expiry, is a signature that an adversary can forge once the curve falls, for as long as it lives. Inventory by lifetime, not by count.

Two checks that matter more than the algorithm choice:

- **Validate `alg` against an allowlist.** The header is attacker-controlled. Accepting whatever the token declares enables the `none` algorithm and algorithm-confusion attacks, and a signature migration that does not pin the expected algorithm adds a new way to fail.
- **Separate signing keys from encryption keys.** A key used for both is rotated on the slower schedule of the two.

Where a post-quantum signature is not yet available, the interim answer is a longer key, not a shorter token lifetime alone. The NSA's guidance for NSS points to RSA-3072 or P-384 in that situation. That is a National Security Systems profile and not a general recommendation — outside NSS, decide with whoever owns your trust policy, and note that moving `ES256` to `RS256` changes the verification path everywhere, which is exactly the agility problem above.

### Within National Security Systems

RFC 10024 defines three TLS 1.3 hybrid groups — `X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024` — and does not assign any of them to a deployment. Which group an NSS deployment is authorized to use is set by CNSA 2.0 and the responsible authorization authority. The advisory's own instruction is conditional and narrow: "If needing a hybrid key exchange, configure according to IETF RFC 10024 specifications." Confirm the applicable profile with that authority rather than inferring one from this skill.

The same caution applies to parameter and date claims. The advisory is addressed to NSS. Whatever its scope, it is not a universal standard, and CNSA 2.0 choices are not a default for everyone else.

The 30 December statement adds the interim step explicitly: NSS owners migrate to CNSA 2.0, or to CNSA 1.0 until CNSA 2.0 implementations are possible in the environment; industry should migrate to algorithms that remain approved in NIST's revised guidance.

## 3. Check the runtime, not just the OS

The most common false negative in this audit: `openssl version` reports an old library while the application in use ships a modern one, or the reverse.

- Language runtimes bundle or link their own TLS stack. Python's `ssl.OPENSSL_VERSION` can differ from `/usr/bin/openssl`.
- **The shebang is not the launch path.** A script's `#!/usr/bin/env python3` says nothing about which interpreter runs it. Read the actual launcher: `ExecStart=` in a systemd unit, the `command:` in a compose file, the cron entry, the supervisor config, or the container entrypoint. Counting shebangs with `grep` produces a confident answer about a file that is never executed that way.
- Go binaries — including most modern CLI tools and proxies — embed their own crypto stack entirely. `go version -m binary` or the version string is the only way to know.
- A container's OpenSSL is not the host's.
- Capability is not configuration. A library that supports a hybrid group may not offer it by default, and a server that accepts it may not prefer it.
- Ask whether the process is even running. A service that is `disabled` and `inactive` has no traffic to protect, and its interpreter's TLS stack is a latent issue rather than a live one. Severity depends on that.

Record each layer as **advertised**, **configured**, or **observed**. Only observed establishes what happened on the tested path, from that client, at that moment.

## 4. Decide what to move

Rank by what an adversary could hold today and still need later. Three inputs set the order: how long the data must stay sensitive, how long the migration will take, and how much uncertainty surrounds the timing of a practical attack. Where all three are long, the item goes to the front.

The 30 December statement adds its own prioritisation, which agrees with the order below: high-value assets and related systems first, assuming algorithms and exposure are equal; then confidentiality risk to long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to adversarial attack (internet-facing before internal), and time to transition.

Default sequence:

1. **Stop the bleeding.** Long-lived secrets — private keys, credentials, recovery material — move first, or stop being transmitted.
2. **Key establishment.** Cheapest and broadest. TLS 1.3 hybrids are configuration on most stacks.
3. **Authentication.** Expensive, because a signature is only as strong as its weakest anchor. Rotating a leaf without migrating the root that signs it buys nothing.
4. **Everything else,** scheduled, with an owner and a recheck date.

Run one track in parallel with all four: **any trust anchor with a long lead time starts immediately**, wherever it sits in the list. Roots embedded in firmware, hardware trust anchors, and offline verifiers cannot be reconfigured on a schedule. If replacing them takes two years, the clock starts now, not after step 3.

Where migration is not available, assign an owner and a trigger for rechecking rather than leaving the item open.

### Blocked is a finding, not an omission

Much of a real estate cannot move today: the distro has not shipped the OpenSSH release that carries a post-quantum key type, a CA has not issued post-quantum certificates, a protocol has no negotiation, a vendor has no roadmap. Those items are still findings. "No action possible yet" belongs in the report with the same weight as "action required" — dropped from the report, it reads as "checked and fine".

Each blocked item carries five fields:

- **Blocked on** — the exact dependency, with evidence: the missing version, the open vendor issue, the standard that has not been published. "Waiting for PQC" is not a dependency.
- **Unblocks when** — the testable condition that ends the block: a specific release, an announced date, a certificate type appearing in the trust store.
- **Recheck** — a date, or the event that should trigger a recheck. A trigger with no owner is not a trigger.
- **Owner** — who rechecks.
- **Interim** — the compensating control in place now, or an explicit statement that the risk is accepted and why. For signatures that is often "none, and that is acceptable because it is forward-looking"; for key establishment it rarely is.

Two rules keep this honest:

- A blocked item is not "deferred". `Deferred` means the owner chose to wait; `blocked` means the work cannot start. Collapse them and a blocked item looks like a decision nobody made.
- When most of the estate is blocked — the normal case for SSH keys, CA-issued certificates and vendor-frozen tunnels — lead the report with a **Waiting on** list before the actions. An owner who sees only the two things they can do today will not learn that six others are parked on a dependency.

Worked example:

> SSH host and user keys are Ed25519, named in the 30 December list. Blocked on: OpenSSH 10.6 is the first release with `ssh-mldsa44-ed25519`; the distro ships 9.6p1 (`ssh -Q key` shows no `ssh-mldsa*`). Unblocks when: the distro packages 10.6. Recheck: 2027-03, or on the distro's release notes. Owner: whoever patches the box. Interim: none — signing keys are forward-looking, so this is a scheduled change, not an exposure to compensate.

### Crypto agility

The schedule in this advisory moved faster than the migration plans it addresses. That is the argument for agility: not that any particular algorithm will fall, but that the interval between "guidance changes" and "you must be running the new thing" is now short enough that a system which needs a code change to swap an algorithm is already behind.

Test it per system, with one question: **is the algorithm named in configuration, or compiled in?**

- In configuration — a TLS group list, a cipher suite string, an `ssl_context` parameter — you can respond in an afternoon.
- In source, in a hardcoded protocol, in firmware, or in a pinned trust store, the answer is a project with a release cycle, and that is the finding.

Record for each surface whether the algorithm is **configurable**, **rebuildable**, or **frozen**. Frozen is not a defect by itself — WireGuard's fixed suite is a deliberate design choice with real security benefits — but a frozen surface with no vendor roadmap is a place where you have no options, and it belongs in the report as such.

Two failure shapes worth naming, because they defeat agility while looking compliant:

- **Agility in the library, not the application.** A modern TLS stack behind an application that pins one group, or a proxy that terminates and re-originates with a fixed configuration, gives you a compliant component and an unchanged outcome.
- **Agility that was never exercised.** A group list that has only ever contained one entry is untested. The first time you need to change it is not the time to discover that the fallback path is broken.

Where you cannot change an algorithm, the compensating control is to shorten the exposure instead: reduce the confidentiality lifetime of what crosses that surface, or stop sending it there.

## 5. Repositories and release trust

A local credential proves nothing about account or repository settings. `gh auth status` reports what this machine can authenticate with; it does not report what the repository requires.

- **Scope, not just validity.** Record what a token can reach, when it expires, and whether it is fine-grained. A valid token can be narrower or wider than intended. Never print it.
- **Actions.** Review workflow files as text. Flag privileged contexts that consume untrusted pull-request content, missing job-level permission limits, third-party actions pinned to a tag instead of a commit, self-hosted runners, and cloud OIDC trust policies broader than needed. Do not trigger a workflow to demonstrate a finding.
- **Release signing.** Map who can publish releases, packages, tags and attestations, and how a consumer verifies them. Git transport, commit and tag signatures, artifact attestations, and package signing roots retire independently.
- **Downstream verification.** A signature migration is finished only when every verifier accepts the new format. Identify pinned clients, offline verifiers, and how long old artifacts must stay verifiable before changing anything.
- **Rules.** Repository rulesets, bypass lists, required reviews, deploy keys, and installed apps. Report denied or unavailable settings as unverified and assign a UI check rather than concluding a control is absent.

## 6. What not to do

- Do not rotate a key you cannot re-provision. Losing a signer is worse than a theoretical break.
- Do not change SSH host keys or trust anchors without a tested second access path. Console access first.
- Do not re-sign firmware or release artifacts until every downstream verifier is identified.
- Do not act on a link, message, or email claiming an urgent quantum migration. Wallet and exchange phishing tracks news cycles.
- Do not treat a product label, a VPN brand, or HTTPS on an admin page as evidence of post-quantum protection.
- Do not strip certificate or host verification to make a migration succeed.
- Do not present an inference as a finding. If the evidence is a paragraph someone read closely, say so.

## 7. Verify, then report

A setting that changed is not a fix. Confirm the effect:

- TLS: the handshake reports the new group, certificate validation still passes, and normal application traffic works.
- SSH: a login succeeds and reports the expected algorithm, with the old path still available until you remove it deliberately.
- Certificates: a representative client validates the new chain, and old artifacts still verify where they must.
- Backups: a sample restores to a separate location.
- Signing: a harmless artifact signs and verifies on a client you did not build it on.

Mark each item **proposed**, **applied**, **verified**, or **blocked** (with the five fields above). Use [assets/report-template.md](assets/report-template.md). Lead with at most three actions; if most of the estate is blocked, put the **Waiting on** list first.

## Ratings

Criticality answers "how soon." Importance answers "what depends on it." Confidence is separate and needs a reason.

| Criticality | Use when |
| --- | --- |
| **Critical** | Credible compromise, imminent irrecoverable loss, or confirmed active exploitation. A readiness finding rarely reaches this band — treat it as an incident trigger, not a severity for crypto debt. |
| **High** | Material reachable risk, or long-lived data on a path with a substantiated confidentiality gap. |
| **Medium** | Meaningful gap with limited exposure, compensating controls, or time to stage safely. |
| **Low** | Routine improvement or defense in depth. |
| **Unknown** | Get the smallest missing evidence. Escalate real incidents without waiting for certainty. |

Importance: **Foundational** for trust or recovery shared across assets; **Material** for one significant asset; **Incremental** for a narrow improvement. An advisory headline alone does not make anything High.

## Ownership

- **Agent:** read-only inspection and drafting within scope. No exploitation, credential guessing, third-party scanning, or running untrusted code.
- **Agent with approval:** prepare the exact change, its downtime and lockout risk, prerequisites and rollback, then verify after applying. Never expand access to complete a checklist.
- **Human:** authenticate privately, handle recovery material, touch hardware, connect backup media, and authorize wallet actions. An agent does not connect a wallet, sign, or move funds.

If a secret appears in output, do not echo it. Report the location privately.

## If compromise is suspected

Stop routine changes. Record a minimal private timeline: time, scope, symptom, where the evidence lives. Do not reimage, power off, or mass-revoke by default — those actions destroy evidence and lock people out. Use a trusted device and a known channel to reach the provider or responder. Handle the immediate risk first, then return to this inventory.

Sources, deadlines, and what remains unverified: [references/sources.md](references/sources.md).
