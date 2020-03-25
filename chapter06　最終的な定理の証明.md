
<br />
<br />
<br />

### 定理6-1
```idris
makeLimitedDivSeq : (n : Nat)
  -> ((z : Nat) -> ((FirstLimited . allDivSeq) z -> (AllLimited . allDivSeq) z))
    -> (FirstLimited . allDivSeq) n
makeLimitedDivSeq n firstToAll = wfInd {P=(\z=>(FirstLimited . allDivSeq) z)} {rel=LT'} (step firstToAll) n where
  step : ((z : Nat) -> ((FirstLimited . allDivSeq) z -> (AllLimited . allDivSeq) z))
    -> (x : Nat) -> ((y : Nat) -> LT' y x -> (FirstLimited . allDivSeq) y)
      -> (FirstLimited . allDivSeq) x
...
    -- 例 6 mod 9
    step firstToAll (S (S (j + j + j)))     rs | ThreeOne
      = (IsFirstLimited09 j . firstToAll j) (rs j $ lteToLt' $ lte18t15 j)
...
```

<br />

整礎帰納法と場合分けを使って証明する。  
各場合分けの数に対し、  
1. `rs`を使って数を小さくし、  
2. `firstToAll`を使って述語を`AllLimited`に変え、  
3. `IsFirstLimitedxx`を使って述語と数を元に戻す。  

___
（以下の表の`6t+3`を、ソースコードでは`n`としている）  
No.|場合|拡張star変換|変換後|小さくなったか
|:---|:---|:---|:---|:---
　|_0 mod 9_|
1|9|base caseなので無し||
||||
2|72t+45|E[2,-4] y=x/12-3/4|6t+3|72t+45 > 6t+3
||||
3|216t+81|DE[3,0,-4] y=x/18-3/2|12t+3|216t+81 > 12t+3
4|216t+153|AE[6,-2,-4] y=x/9-8|24t+9|216t+153 > 24t+9
5|216t+225|FE[5,0,-4] y=2x/9-5|48t+45|216t+225 > 48t+45
||||
6|108t+27|CF[4,1,-2] y=8x/9-3|96t+21|108t+27 > 96t+21
7|108t+63|BF[1,3,-2] y=4x/9-1|48t+27|108t+63 > 48t+27
8|108t+99|EF[2,1,-2] y=2x/9-1|24t+21|108t+99 > 24t+21
　|_6 mod 9_|
9|18t+15|C[4,-4] y=x/3-2|6t+3|18t+15 > 6t+3
　|_3 mod 9_|
10|3|base caseなので無し||
11|36t+21|B[1,-2] y=x/6-1/2|6t+3|36t+21 > 6t+3
12|108t+39|DB[3,-1,-2] y=x/9-4/3|12t+3|108t+39 > 12t+3
13|108t+75|AB[6,-3,-2] y=2x/9-23/3|24t+9|108t+75 > 24t+9
14|108t+111|FB[5,-1,-2] y=4x/9-13/3|48t+45|108t+111 > 48t+45
___

`IsFirstLimitedxx`の正当性については、
[chapter08](chapter08　IsFirstLimitedxxの正当性)
を参照してください。  

<br />
<br />
<br />

### 定理6-2
```idris
-- 最終的な定理
limitedDivSeq : (n : Nat) -> (FirstLimited . ProofColDivSeqBase.allDivSeq) n
```

### 手での証明
1. `∀n.First.Seq n -> ∀n.All.Seq n`と`∀n.All.Seq n -> ∀n.First.Seq n`より、`∀n.First.Seq n <-> ∀n.All.Seq n`が言える。  
2. 外延的等価性により、`∀n.First.Seq n <-> ∀n.All.Seq n`から`First.Seq <-> All.Seq`(1)が言える。  
3. `makeLimitedDivSeq`を(1)で書き換えて、`∀z.(First.Seq z -> First.Seq z) -> ∀n.First.Seq n`(2)が言える。  
4. (2)に`\_->id`を渡して、最終的な定理`∀n.First.Seq n`を得る。  

### Isabelleでの参考証明
[Checkmate.thy](https://github.com/righ1113/collatzProof_DivSeq/blob/master/program3/Checkmate.thy)を参照してください。  

<br />
<br />
<br />
