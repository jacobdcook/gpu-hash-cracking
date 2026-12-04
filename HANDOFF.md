# HANDOFF — gpu-hash-cracking

## State (2026-10-01)
Complete and working. Real crack run done on the RTX 4090.
- scripts/gen_hashes.py: pure-Python NTLM/MD4 generator, 12 synthetic users. Self-test passes.
- scripts/crack.sh: dictionary -> rules -> mask -> bcrypt progression.
- RESULTS.md + results/cracked_*.txt: REAL results. NTLM 9/12, MD5 9/12, SHA256 9/12, bcrypt 3/12 (same nine plaintexts fall to all three fast hashes; only algorithm speed differs).
- Benchmarks real, re-measured 2026-12-02 with hashcat 8.0.0 (optimized kernels) on an idle 4090: NTLM 268.2 GH/s, bcrypt cost-12 ~1.9 kH/s (cost-5 default benchmark ~236 kH/s). NTLM ~140M x faster than bcrypt cost 12.
- docs/defense.md: blue-team detections (ties to ad-attack-lab).

## Notes
- rockyou.txt and ANSWER_KEY.csv are gitignored. cracked_*.txt hold SYNTHETIC plaintext (safe to commit).
- Scripts use `hashcat` on PATH. The 2026-12-02 benchmark was taken with hashcat 8.0.0 (optimized kernels).

## Not done
- Nothing required. Optional: add OneRuleToRuleThemAll, combinator attacks.
