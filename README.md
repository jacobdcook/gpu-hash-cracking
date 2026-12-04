# GPU Hash Cracking Lab

> **Accuracy note.** An earlier version of this README and RESULTS.md listed
> bcrypt at 211 kH/s and claimed NTLM was "~1.18 million times" faster. That
> 211 kH/s is hashcat's *default* bcrypt benchmark, which runs at cost 5 — not
> the cost-12 hashes used here. Measured at cost 12, bcrypt is ~1.9 kH/s, so
> NTLM is about 140 million times faster. The numbers below are
> corrected. The companion AD lab is described as the intended attack chain,
> not a claim that a full end-to-end AD compromise was executed in this repo.

Password-cracking workflow on an RTX 4090, from hash generation through
dictionary, rule, and mask attacks, with a defensive readout for each step.
Everything is synthetic: hashes are generated locally from a fake corporate
user list. No real credentials are involved.

The user list mirrors `CORP.LOCAL` in the companion
[`ad-attack-lab`](../ad-attack-lab) repo, so NTLM hashes dumped from that lab
(via `secretsdump`) and Kerberoast / AS-REP tickets land in this exact
workflow. The two repos are one attack chain: **compromise AD → dump hashes →
crack here → escalate.**

## Why this exists

Hiring managers in detection and SOC roles ask whether you actually understand
offense. "I ran hashcat once" is not that. This shows the full method, the
*ceiling* of each technique, real numbers from real hardware, and — the part
that matters for a blue-team role — what each attack looks like from the
defender's side.

## Hardware

- GPU: NVIDIA RTX 4090 (24 GB), driver 580
- hashcat 8.0.0, optimized kernels (`-O`), CUDA backend; speeds measured 2026-12-02 on an idle GPU

## Layout

```
scripts/gen_hashes.py   generate the synthetic hash set (pure-Python NTLM/MD4)
scripts/crack.sh        run the dictionary -> rules -> mask progression
hashes/                 generated synthetic hashes (plaintext ANSWER_KEY.csv stays local/gitignored)
wordlists/              rockyou (gitignored, fetch script below)
results/                cracked output + RESULTS.md (synthetic creds only; see note below)
docs/                   methodology and defense notes
```

## Run it

```bash
# 1. wordlist (gitignored)
curl -sL -o wordlists/rockyou.txt \
  https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt

# 2. generate the synthetic hashes
python3 scripts/gen_hashes.py

# 3. crack, escalating dictionary -> rules -> mask
bash scripts/crack.sh
```

## Results

Full table and per-user outcome in [RESULTS.md](RESULTS.md). Headline on an RTX 4090:

| Hash | hashcat speed | Cracked (12 synthetic users) |
|---|---|---|
| NTLM | 268 GH/s | 9/12 (dictionary + rules + mask) |
| MD5 | 155 GH/s | 6/12 (dictionary + rules) |
| SHA-256 | 20.6 GH/s | 6/12 (dictionary + rules) |
| bcrypt (cost 12) | ~1.9 kH/s | 3/12 (dictionary only — slow hash) |

NTLM is about **140 million** times faster to attack than bcrypt (cost 12) on
the same card — 268 GH/s versus ~1.9 kH/s. That single ratio is the argument
for slow, salted password hashing. (The old "1.18 million" figure compared NTLM
against hashcat's default cost-5 bcrypt benchmark, not cost 12.)

## The attack progression (and its ceiling)

1. **Dictionary** (`-a 0` rockyou): catches reused and leaked passwords as-is —
   `P@ssw0rd`, `password1`, `Welcome123`, `qwertyuiop`.
2. **Rules** (`-r best66`, then `-r dive`): mangles each word — capitalize,
   append a digit, leetspeak. `best66` catches `Letmein!1` and `Monkey123!`; the
   larger `dive` set reaches the Season+Year shape and catches `Summer2024!`,
   `Falcons2023` and `Spring2024`.
3. **Mask** (`-a 3 ?u?l?l?l?l?l2024!`): brute-forces a *known structure*. Here it
   added nothing new — `dive` had already mangled wordlist words into the
   Season+Year shape. That is the lesson: a big rule set reaches patterns you
   would otherwise hand-write a mask for.
4. **Ceiling**: a 15-char random password and a symbol-heavy service account
   survived everything. Length and randomness win. bcrypt survived the same
   wordlist that fell instantly as NTLM, purely because it is slow.

## Defensive readout (the blue-team half)

See [docs/defense.md](docs/defense.md). Short version:

- **Prevent crackability at the source**: long passphrases (length beats
  complexity), ban the Season+Year pattern, kill weak service-account
  passwords, use managed/group service accounts so there is no crackable
  password at all.
- **Algorithm is a control**: NTLM and unsalted MD5 are the problem. Modern
  apps should use bcrypt/scrypt/argon2. You cannot out-hardware a slow hash.
- **Detect the theft, not the crack**: cracking happens offline on the
  attacker's box — invisible to you. So you detect the *dump*: `secretsdump` /
  DCSync (replication from a non-DC), LSASS access, Volume Shadow Copy abuse,
  and Kerberoast (bulk TGS-REP requests, especially RC4). Those map to the
  detections in the AD lab repo.

## Data note

Everything committed here is synthetic. The generated hash files
(`hashes/*.txt`) and the cracked outputs (`results/cracked_*.txt`) come from a
fake corporate user list produced by `scripts/gen_hashes.py`; no real
credentials are involved. The plaintext mapping (`hashes/ANSWER_KEY.csv`) is
gitignored and never committed, so the repo shows the workflow without shipping
a ready-made plaintext key.

## Ethics

Synthetic hashes only. This is for learning offense to build better defenses,
on hardware the author owns. Do not run attacks against systems you are not
authorized to test.
