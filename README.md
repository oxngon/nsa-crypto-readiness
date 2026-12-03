# NSA Crypto Readiness

A portable [Agent Skill](https://agentskills.io/) that finds where cryptography protects your data, access and holdings, decides what to upgrade in response to the December 2026 NSA post-quantum advisory, and verifies that the change worked.

It is for one laptop or a production estate: individuals, households, small teams, and anyone who has to answer "are we affected?" with something better than a guess.

## Install

```bash
npx skills add oxngon/nsa-crypto-readiness --skill nsa-crypto-readiness
```

The [Skills CLI](https://github.com/vercel-labs/skills) lets you choose which agents to install it for. Run it from your project, or add `-g` to install for your user across projects. The installer requires Node.js 22.20 or later; the skill itself does not.

You can also ask your agent:

> Install the `nsa-crypto-readiness` skill from https://github.com/oxngon/nsa-crypto-readiness for this project. Use my agent's documented skill directory.

### Manual installation

Copy the [`nsa-crypto-readiness` folder](nsa-crypto-readiness/) into your agent's personal skills directory, keeping the folder name:

| Agent | Resulting path | Invoke |
| --- | --- | --- |
| [Claude Code](https://code.claude.com) | `~/.claude/skills/nsa-crypto-readiness/SKILL.md` | `/nsa-crypto-readiness` |
| [Claude Code](https://code.claude.com) | `~/.claude/skills/nsa-crypto-readiness/SKILL.md` | `/nsa-crypto-readiness` |
| [Claude Code](https://code.claude.com) | `~/.claude/skills/nsa-crypto-readiness/SKILL.md` | `/nsa-crypto-readiness` |

If your assistant has no skill loader, paste the contents of [`SKILL.md`](nsa-crypto-readiness/SKILL.md) into the conversation and ask it to follow them. No scripts, packages, or API keys are needed. What the agent can check depends on the tools it has; anything it cannot reach becomes a question for you.

## Try it

> Use nsa-crypto-readiness for a read-only pass on my Mac. I care about my SSH keys, my browser, and whether I can restore my backups. Give me three next steps and tell me what you could not verify.

Or for a team:

> Use nsa-crypto-readiness on this repository and our TLS inventory. Separate edge from origin, and key exchange from certificate authentication. Mark anything you cannot observe as unverified.

## What it will not do

It does not exploit anything, scan networks you do not own, or handle your keys, seed phrases, or recovery material. It will not connect a wallet, sign a transaction, or move funds. Migration steps that carry lockout or downtime risk are presented for you to approve, with the rollback spelled out.

## Sources

The skill is built on primary documents: the [NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), the [ONCD/NSA/CISA joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), the [vendor statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) signed by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle, [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html), and the [OpenSSH 10.6 notes](https://www.openssh.com/txt/release-10.6).

[`references/sources.md`](nsa-crypto-readiness/references/sources.md) records what each document actually says, what has been inferred from it, and what remains unknown — including the fact that no published document names a broken algorithm. Read it before repeating any claim about affected curves.

## License

The skill and README are available under the [MIT License](LICENSE). Linked third-party materials remain under their own terms. Not affiliated with or endorsed by any organization named here.
