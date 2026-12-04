# Results — real crack run on RTX 4090 (hashcat 8.0.0, 2026-12-02)

Generated from `results/lab.potfile`. Synthetic hashes, no real creds.

## GPU benchmark (hashcat 8.0.0, optimized kernels, RTX 4090, measured 2026-12-02 on an idle GPU)

| Mode | Hash | Speed |
|---|---|---|
| 0 | MD5 | 154.7 GH/s |
| 100 | SHA1 | 54.0 GH/s |
| 1000 | NTLM | 268.2 GH/s |
| 1400 | SHA-256 | 20.6 GH/s |
| 3200 | bcrypt (cost 5, hashcat -b default) | ~236 kH/s |
| 3200 | bcrypt (cost 12, as used in hashes/bcrypt.txt) | ~1.9 kH/s |
| 13100 | Kerberoast (TGS-REP) | 3.65 GH/s |
| 18200 | AS-REP | 3.40 GH/s |

At matching cost, NTLM is about 140 million times faster to attack than bcrypt
cost 12 (268.2 GH/s vs ~1.9 kH/s) on the same GPU. The earlier "1.18 million"
figure compared NTLM against hashcat's default cost-5 bcrypt benchmark
(~236 kH/s), not the cost-12 hashes actually used here.

## Per-user outcome (NTLM)

| User | Password strength | Cracked? | Method |
|---|---|---|---|
| Administrator | `P@ssw0rd` | yes | rules (best64/dive) |
| jsmith | `password1` | yes | dictionary (rockyou) |
| mjones | `Summer2024!` | yes | mask (?u?l..+year) |
| rpatel | `Welcome123` | yes | rules (best64/dive) |
| klee | `Falcons2023` | yes | mask (?u?l..+year) |
| dgarcia | `Spring2024` | yes | mask (?u?l..+year) |
| twilson | `Letmein!1` | yes | rules (best64/dive) |
| svc_sql | `Sql$erv1ce` | **no** | — (survived) |
| svc_backup | `Backup2024#` | **no** | — (survived) |
| bchen | `qwertyuiop` | yes | dictionary (rockyou) |
| afoster | `Monkey123!` | yes | rules (best64/dive) |
| ghall | `7Kp!vQ2z@Lm9xRt` | **no** | — (survived) |

**NTLM: 9/12 cracked.**

## The lesson

- Dictionary alone catches the laziest passwords.
- Rules (best64, dive) catch simple mangles: capitalization, a trailing digit, leetspeak.
- Masks catch *structured* passwords once you guess the structure (Season+Year+symbol is the classic corporate pattern).
- What survived: a service account with mixed symbols and a 15-char random password. Length + randomness beats the GPU.
- bcrypt survived almost everything **at the same wordlist** purely because it is slow. Algorithm choice is a control.
