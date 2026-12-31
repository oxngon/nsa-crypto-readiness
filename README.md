# NSA Crypto Readiness

A portable [Agent Skill](https://agentskills.io/) that finds where cryptography protects your data, access and holdings, decides what to upgrade in response to the December 2026 NSA post-quantum advisory, and verifies that the change worked.

It is for one device or a production estate: individuals, households, small teams, and anyone who has to answer "are we affected?" with something better than a guess.

## Install

```bash
npx skills add oxngon/nsa-crypto-readiness --skill nsa-crypto-readiness
```

The [Skills CLI](https://github.com/vercel-labs/skills) lets you choose which agents to install it for. Run it from your project, or add `-g` to install for your user across projects. The installer requires Node.js 22.20 or later; the skill itself does not.

You can also ask your agent:

> Install the `nsa-crypto-readiness` skill from https://github.com/oxngon/nsa-crypto-readiness for this project. Use my agent's documented skill directory.

### Manual installation

Copy the [`nsa-crypto-readiness` folder](nsa-crypto-readiness/) into your agent's skill directory, keeping the folder name. Keep `references/` and `assets/` beside `SKILL.md` — the skill tells the agent to read them.

| Agent | Resulting path | Invoke |
| --- | --- | --- |
| [Claude Code](https://code.claude.com) | `~/.claude/skills/nsa-crypto-readiness/SKILL.md` | `/nsa-crypto-readiness` |
| [Codex](https://developers.openai.com/codex/build-skills) | `~/.agents/skills/nsa-crypto-readiness/SKILL.md` | `$nsa-crypto-readiness` |
| [OpenCode](https://opencode.ai/docs/skills) | `~/.config/opencode/skills/nsa-crypto-readiness/SKILL.md` | `@nsa-crypto-readiness` |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | `~/.hermes/skills/nsa-crypto-readiness/SKILL.md` | `/nsa-crypto-readiness` |

OpenCode and Codex also read `.agents/skills/`, so one copy there can serve several agents. If yours is not listed, check its documentation for a skill directory — the format is the open Agent Skills standard.

### Without a skill loader

Paste [`SKILL.md`](nsa-crypto-readiness/SKILL.md) into the conversation and ask the assistant to follow it. That loses two things the skill depends on: the agent will not automatically read [`references/sources.md`](nsa-crypto-readiness/references/sources.md), which separates what the source documents say from what has been inferred about them, and it will not have the report template. Paste those two files too if you want the full behaviour. No scripts, packages, or API keys are needed.

What the agent can check depends on the tools it has. Anything it cannot reach becomes a question for you.

## Try it

> Use nsa-crypto-readiness for a read-only pass on my Mac. I care about my SSH keys, my browser, and whether I can restore my backups. Give me three next steps and tell me what you could not verify.

Or for a team:

> Use nsa-crypto-readiness on this repository and our TLS inventory. Separate edge from origin, and key exchange from certificate authentication. Mark anything you cannot observe as unverified.

## What it will not do

It does not exploit anything, scan networks you do not own, or handle your keys, seed phrases, or recovery material. It will not connect a wallet, sign a transaction, or move funds. Migration steps that carry lockout or downtime risk are presented for you to approve, with the rollback spelled out.

## Sources

The skill is built on primary documents: the [30 December follow-up joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/), which names the algorithms to migrate and tiers them; [NIST's Cryptographic Algorithm Transitions page](https://csrc.nist.gov/projects/crypto-transitions), which puts dates on them (P-256 and Ed25519 deprecated now, disallowed after 31 December 2027; RSA and P-384-and-larger deprecated after 31 December 2028; general disallowance planned after 31 December 2032); [Executive Order 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) of 22 June 2026; the [NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), the [ONCD/NSA/CISA joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), the [NCSC statement](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research), the [vendor statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) signed by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle, [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html), and the [OpenSSH 10.6 notes](https://www.openssh.com/txt/release-10.6). The [Anthropic–OpenAI joint statement](https://www.anthropic.com/news/joint-statement-cryptography) of 5 December 2026 is the labs' own confirmation that a finding exists: they report weaknesses in deployed cryptography found separately, state the flaws are mathematical and pre-existing, state that NIST's post-quantum standards are unaffected, commit to migrating their own systems by the first half of 2027, and state that they will not publish their methods. The [Ethereum Foundation's BN254 warning](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) of 6 December is the first institutional advisory to name a specific curve as insecure against classical attackers, and the first to attach user-level instructions to it.

[`references/sources.md`](nsa-crypto-readiness/references/sources.md) quotes the passages that matter, separates them from interpretation, and lists what remains unknown — including that no attack, cost, or evidence of exploitation has been published for any curve, and that the labs have said they will not publish the method. One curve, BN254, has been publicly declared insecure by its main institutional user; the published lattice papers are explicitly not the finding. Read it before repeating any claim about affected curves.

## Update, 30 December 2026

The USG follow-up statement names what the 1 December advisory only asked you to inventory: DSA, deprecated Diffie-Hellman groups (IKE 22, 23, 24), pairing-based cryptography, and prime-field curves other than P-384/P-521 — including P-256, ECDH P-256 and Ed25519. DSA, deprecated DH and pairing-based are to be mitigated immediately; elliptic-curve cryptography transitioned quickly. NIST's transition page, updated the same day, dates it: P-256 and Ed25519 are deprecated now and disallowed after 31 December 2027; RSA and P-384-and-larger deprecated after 31 December 2028; general disallowance planned after 31 December 2032.

The checklist is unchanged; what changed is that the same items now carry an instruction and a date. The "no new dates" reading is stale — see the traps in `references/sources.md`.

## License

The skill and README are available under the [MIT License](LICENSE). Linked third-party materials remain under their own terms. Not affiliated with or endorsed by any organization named here.

---

## Editorial: the most coherent reading of the guidance

**Editorial.** Originally an interpretation; now corroborated in public by a named researcher, though still not a published result. Added 2026-12-04, updated 2026-12-06.

Alfred Menezes (co-author of the *Handbook of Applied Cryptography*) offered the most coherent read: the NSA guidance is consistent with a non-galactic n^(1/3) algorithm for ECDLP. Justin Drake of the Ethereum Foundation now states the same shape publicly — secp256k1 "can no longer be considered unconditionally safe," with a `2^{n/3}` attack degrading it to about 85 bits — while explicitly calling the runtime figures "speculative best guesses." Treat the exponent as a well-placed estimate, not a result.

Run the numbers:

- **P-256:** 2^85 operations. At 10^18 ops/sec — a large nation-state cluster — that's about one year per key. Feasible, but barely.
- **P-384:** 2^128. At the same rate: 10^13 years. Untouchable.
- **RSA-3072:** untouched.
