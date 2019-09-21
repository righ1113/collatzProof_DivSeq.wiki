<br />
<br />
<br />

`FirstLimited`と`AllLimited`の値コンストラクタの正当性を説明する。  

<br />

# codata FirstLimited : CoNat -> List (CoList Integer) -> Type
## Ddown
```idris
    Ddown               : (n : Nat) -> FirstLimited (S d) $ allDivSeq n -> FirstLimited d $ allDivSeq n
```
型`FirstLimited`の真偽は、CoNat`d`に依らないので、`(S d)`で真なら、`d`でも真である。  

<br />
<br />
<br />

# codata AllLimited : CoNat -> List (CoList Integer) -> Type
## ForallFtoForallA
```idris
    ForallFtoForallA : ((n : Nat) -> FirstLimited d $ allDivSeq n)
      -> ((k : Nat) -> AllLimited d $ allDivSeq k)
```
全ての`n`に対して`FirstLimited`が真ならば、全ての`n`に対して`AllLimited`も真である。  

<br />
<br />
<br />
