# duzus-bom-audit design notes

These design notes explain why duzus-bom-audit keeps its bom audit report sorted, small and free of runtime dependencies.

Goals: bom audit for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names often differ only in case, spaces or punctuation, so the parser treats that case explicitly.
