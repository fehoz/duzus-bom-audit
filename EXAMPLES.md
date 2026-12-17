# duzus-bom-audit examples

Worked examples for duzus-bom-audit: each one shows a small input with a bom audit problem and the exact report it produces.

## Example 1

```
$ duzus-bom-audit sample1.txt
duzus-bom-audit: row 1: warn (bom audit)
```

Exit status: 1.

## Example 2

```
$ duzus-bom-audit sample2.txt
duzus-bom-audit: row 2: warn (bom audit)
```

Exit status: 1.

## Example 3

```
$ duzus-bom-audit sample3.txt
duzus-bom-audit: row 3: ok (bom audit)
```

Exit status: 0.

