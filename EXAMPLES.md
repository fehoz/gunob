# gunob examples

Worked examples for gunob: each one shows a small input with a quote guard problem and the exact report it produces.

## Example 1

```
$ gunob sample1.txt
gunob: row 1: ok (quote guard)
```

Exit status: 0.

## Example 2

```
$ gunob sample2.txt
gunob: row 2: fix (quote guard)
```

Exit status: 1.

## Example 3

```
$ gunob sample3.txt
gunob: row 3: warn (quote guard)
```

Exit status: 1.

