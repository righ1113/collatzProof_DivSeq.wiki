<br />
<br />
<br />

`FirstLimited`と`AllLimited`の値コンストラクタの正当性を説明する。  
- `FirstLimited` ： 完全割数列は有限長である  
- `AllLimited` ： 完全割数列および拡張完全割数列達は全て有限長である  

<br />

# data FirstLimited : List (CoList Integer) -> Type
## ForallAtoForallF
```idris
    ForallAtoForallF : ((k : Nat) -> (AllLimited . allDivSeq) k)
      -> ((n : Nat) -> (FirstLimited . allDivSeq) n)
```
全ての`k`に対して`AllLimited`が真ならば、全ての`n`に対して`FirstLimited`も真である。  
`∀k.All.Seq k -> ∀n.First.Seq n`。  

## IsFirstLimited01
```idris
IsFirstLimited01    : FirstLimited $ allDivSeq 1 -- 6*<1>+3 = 9
```
`9`の完全割数列は有限長である。  

<br />
<br />
<br />

## allDivSeqの実装の表  
`6t+3`はしていない。  
___
場合|No.|完全割数列|No.|拡張1|No.|拡張2|No.|拡張3|No.|拡張4|No.|拡張5|No.|拡張6
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---
allDivSeq 0(3)|-|[1, 4]|-|...]|-|...]|-|...]|-|...]|-|...]
||||
allDivSeq 1+2(2u) = x|-|divSeq x|2.|12*x+7|9.|3*x+2|11.|6*x+3|4.|9*x+16|13.|4*x+2*u+8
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
