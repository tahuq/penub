# penub examples

Worked examples for penub: each one shows a small input with a variant lint problem and the exact report it produces.

## Example 1

```
$ penub sample1.txt
penub: identifier 1: fix (variant lint)
```

Exit status: 1.

## Example 2

```
$ penub sample2.txt
penub: identifier 2: ok (variant lint)
```

Exit status: 0.

## Example 3

```
$ penub sample3.txt
penub: identifier 3: warn (variant lint)
```

Exit status: 1.

