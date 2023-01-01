## Hello, World!, \$14\log_{256}(96)\approx\$ 11.52 bytes

```python
"Hello, World!
```

Strings start with `"` in Thunno, so you can use `"Hello, World!"`. However, the final `"` is autocompleted, so you can leave it off.

## Cat Program, $0\log_{256}(96)\approx\$ 0 bytes (`W` `E` flags)

```python
```

With the `W` and `E` flags, the whole input is taken as the original string and implicitly output.

## Fibonacci Sequence, \$8\log_{256}(96)\approx\$ 6.58 bytes (`Y` `-` flags)

```python
R{xyAx+Y
```

Explanation:

```python
R{xyAx+Y   # Full program. An implicit input is taken.
           # The - flag reduces this by 1.
R{         # Loop that many times:
  xy  +    #  Add x and y together
   yAx     #  While storing y in x
       Y   #  And storing the result in y
           # After the loop, the Y flag pushes y
           # Which is output implicitly afterwards
```

Note that `x` defaults to 0 and `y` defaults to 1.

## ASCII Codepage, \$6\log_{256}(96)\approx\$ 4.94 bytes (`N` flag)

```python
zC16Ap
```

Explanation:

```python
zC16Ap   # Full program. No inputs.
zC       # Push the ASCII codepage as a string
  16Ap   # Split into chunks of length 16
         # The N flag automatically joins by newlines
         # And then it is output implicitly
```

## Asterisk Triangle, \$9\log_{256}(96)\approx\$ 7.41 bytes (`d` flag)

```python
R{1+'**ZK
```

Explanation:

```python
R{1+'**ZK   # Full program. An implicit input is taken.
R{          # Loop through range(0, input)
  1+        #  Add one
      *     #  Multiply this
    '*      #  With the string "*"
       ZK   #  Print
            # The d flag stops the implicit print
```