<br />
<br />
<br />

`FirstLimited`と`AllLimited`の値コンストラクタの正当性を説明する。  
- `FirstLimited` ： 完全割数列は有限長である  
- `AllLimited` ： 完全割数列および拡張完全割数列達は全て有限長である  

<br />

# codata FirstLimited : CoNat -> List (CoList Integer) -> Type
## Ddown
```idris
Ddown : (n : Nat) -> FirstLimited (S d) $ allDivSeq n -> FirstLimited d $ allDivSeq n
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
全ての`n`に対して`FirstLimited`が真（つまりコラッツ予想が真）ならば、全ての`k`に対して`AllLimited`も真である。  

<br />
<br />
<br />
