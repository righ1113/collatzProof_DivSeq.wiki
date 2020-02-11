<br />
<br />
<br />

`FirstLimited`と`AllLimited`の値コンストラクタの正当性を説明する。  
- `FirstLimited` ： 完全割数列は有限長である  
- `AllLimited` ： 完全割数列および拡張完全割数列達は全て有限長である  

<br />

# data FirstLimited : List (CoList Integer) -> Type
## IsFirstLimited01
```idris
IsFirstLimited01    : FirstLimited $ allDivSeq 1 -- 6*<1>+3 = 9
```
`9`の完全割数列は有限長である。  

<br />
<br />
<br />

## allDivSeqの実装の表  
___
場合|No.|拡|No.|さ|No.|さ|No.|拡|No.|さ|No.|さ
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---
3|-|[1, 4]|-|...]|-|...]|-|...]|-|...]|-|...]
||||
6{1+2(2u)}+3|2.|E|9.|>|11.|E|4.|E|13.|E
___
<br />
<br />
<br />

# data AllLimited : List (CoList Integer) -> Type
## ForallFtoForallA
```idris
    ForallFtoForallA : ((n : Nat) -> FirstLimited $ allDivSeq n)
      -> ((k : Nat) -> AllLimited $ allDivSeq k)
```
全ての`n`に対して`FirstLimited`が真（つまりコラッツ予想が真）ならば、全ての`k`に対して`AllLimited`も真である。  
`∀n.First$Seq n -> ∀k.All$Seq k`。  

<br />
<br />
<br />
