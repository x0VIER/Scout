---
name: tokenscanner-filter
description: Automated rug-pull detection and malicious token filtering.
license: MIT
compatibility:
  claude-code: ">=0.1.0"
metadata:
  version: "1.2.0"
  author: "Forensic Engineer"
---
# Instructions
1. Perform real-time scan of token liquidity pools.
2. Filter malicious behaviors (mint functions, lock-periods).
3. Report safety confidence score in `codex_redundancy.log`.
