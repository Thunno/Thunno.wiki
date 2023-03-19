## Hello, World!, \$14\log_{256}(96)\approx\$ 11.52 bytes

```python
"Hello, World!
```

[Attempt This Online!](https://ato.pxeger.com/run?1=m72sJKM0Ly9_wYKlpSVpuhbrlDxSc3LydRTC84tyUhQhglA5mBoA)

Strings start with `"` in Thunno, so you can use `"Hello, World!"`. However, the final `"` is autocompleted, so you can leave it off.

## Cat Program, $0\log_{256}(96)\approx\$ 0 bytes (`W` `E` flags)

```python
```

[Attempt This Online!](https://ato.pxeger.com/run?1=m72sJKM0Ly9_WbRSuKtS7IKlpSVpuhZo1E01j9ScnHwdhfD8opwURS6P_HKFxKJUhcr8UoWU_My8dIWS_JTESnuIcgA)

With the `W` and `E` flags, the whole input is taken as the original string and implicitly output.

## Fibonacci Sequence, \$8\log_{256}(96)\approx\$ 6.58 bytes (`Y` flag)

```python
R{xyAx+Y
```

[Attempt This Online!](https://ato.pxeger.com/run?1=m72sJKM0Ly9_wYKlpSVpuhYrgqorKh0rtCMhXKjo0milSKXYRYYGEC4A)

Explanation:

```python
R{xyAx+Y   # Full program. An implicit input is taken.
R{         # Loop that many times:
  xy  +    #  Add x and y together
   yAx     #  While storing y in x
       Y   #  And storing the result in y
           # After the loop, the Y flag pushes y
           # Which is output implicitly afterwards
```

Note that `x` defaults to 0 and `y` defaults to 1.

## ASCII Codepage, \$5\log_{256}(96)\approx\$ 4.12 bytes (`N` flag)

```python
zC6AP
```

[Attempt This Online!](https://ato.pxeger.com/run?1=m72sJKM0Ly9_wYKlpSVpuhZLq5zNHAMgbJhQtJKfUiyUAwA)

Explanation:

```python
zC6AP   # Full program. No inputs.
zC      # Push the ASCII codepage as a string
  6AP   # Split into 6 chunks
        # The N flag automatically joins by newlines
        # And then it is output implicitly
```

## Asterisk Triangle, \$9\log_{256}(96)\approx\$ 7.41 bytes (`d` flag)

```python
R{1+'**ZK
```

[Attempt This Online!](https://ato.pxeger.com/run?1=m72sJKM0Ly9_wYKlpSVpuhYrg6oNtdW1tKK8IXyo8NJopRSl2EWGBhAuAA)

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