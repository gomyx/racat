# racat examples

Worked examples for racat: each one shows a small input with a fold ambiguous problem and the exact report it produces.

## Example 1

```
$ racat sample1.txt
racat: timestamp 1: ok (fold ambiguous)
```

Exit status: 0.

## Example 2

```
$ racat sample2.txt
racat: timestamp 2: fix (fold ambiguous)
```

Exit status: 1.

## Example 3

```
$ racat sample3.txt
racat: timestamp 3: warn (fold ambiguous)
```

Exit status: 1.

