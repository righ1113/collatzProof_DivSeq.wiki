## 土台
無限降下法である。  
証明するのは、レベル2の割数列が全て有限項である事である。  
```idris

P : Nat -> Nat -> Type
P n lv = any unLimited $ allDivSeq (n+n+n) lv = True

postulate infiniteDescent :
  ((n:Nat) -> P (S n) 2 -> (m ** (LTE (S m) (S n), P m 2)))
    -> any unLimited $ allDivSeq Z 2 = False
      -> any unLimited $ allDivSeq (n+n+n) 2 = False

```

## 十分条件1つ目
レベル2の、1以上のコラッツ値cに無限項の割数列があるならば、それより小さいc'にも、無限項の割数列が存在する、である。
### 定理8-1
```idris
  ((n:Nat) -> P (S n) 2 -> (m ** (LTE (S m) (S n), P m 2)))
```
コラッツ値がcである無限項の割数列を仮定して、コラッツ値が小さくなるようなstar変換を施す。  
（star変換を施しても、割数列の無限性は変わらない）  
このときレベルが変わるので、レベルを下げる関数を使って、レベルを2に統一する。  
![img](img/divSeq_LvDown.jpg "レベルを下げる")  
.  
.  
場合分けで証明する。  

場合|star変換1|変換後1|star変換2|変換後2|小さくなったか
|:---|:---|:---|:---|:---|:---
_3 mod 9_|
18t+3|B[1,-2] y=x/6-1/2|3t|||18t+3 > 3t
54t+12|A[6,-4] y=4x/3-7|72t+9|E[2,-4] y=x/12-3/4|6t|54t+12 > 6t
54t+30|A[6,-4] y=4x/3-7|72t+33|C[4,-4] y=x/3-2|24t+9|54t+30 > 24t+9
54t+48|A[6,-4] y=4x/3-7|72t+57|B[1,-2] y=x/6-1/2|12t+9|54t+48 > 12t+9
_6 mod 9_|
9t+6|C[4,-4] y=x/3-2|3t|||9t+6 > 3t
_0 mod 9_|
36t+9|E[2,-4] y=x/12-3/4|3t|||36t+9 > 3t
|||||
108t+27|F[5,-2] y=8x/3-3|288t+69|C[4,-4] y=x/3-2|96t+21|108t+27 > 96t+21
108t+63|F[5,-2] y=8x/3-3|288t+165|B[1,-2] y=x/6-1/2|48t+27|108t+63 > 48t+27
108t+99|F[5,-2] y=8x/3-3|288t+261|E[2,-4] y=x/12-3/4|24t+21|108t+99 > 24t+21
|||||
108t+18|F[5,-2] y=8x/3-3|288t+45|E[2,-4] y=x/12-3/4|24t+3|108t+18 > 24t+3
108t+54|F[5,-2] y=8x/3-3|288t+141|C[4,-4] y=x/3-2|96t+45|108t+54 > 96t+45
108t+90|F[5,-2] y=8x/3-3|288t+237|B[1,-2] y=x/6-1/2|48t+39|108t+90 > 48t+39
|||||
108t+36|F[5,-2] y=8x/3-3|288t+93|B[1,-2] y=x/6-1/2|48t+15|108t+36 > 48t+15
108t+72|F[5,-2] y=8x/3-3|288t+189|E[2,-4] y=x/12-3/4|24t+15|108t+72 > 24t+15
108t+108|F[5,-2] y=8x/3-3|288t+285|C[4,-4] y=x/3-2|96t+93|108t+108 > 96t+93
___
これで十分条件1つ目が成り立った。  

## 十分条件2つ目
レベル2の、コラッツ値0の割数列は、全て有限項である。
### 定理8-2
```idris
    any unLimited $ allDivSeq Z 2 = False
```
これは、実際にプログラムで計算できるので、実行して確認をおこなった。  
[BaseLog0.txt](https://github.com/righ1113/collatzProof_DivSeq/blob/master/program/BaseLog0.txt)を参照してください。  

## 詰め
`any unLimited $ allDivSeq (n+n+n) 2 = False`が言えたので、後はこれのレベルを0まで下げて、完成である。

### 定理8-3
```idris

allDivSeqInfFalse' : any unLimited (allDivSeq (n+n+n) 2) = False
allDivSeqInfFalse' = infiniteDescent unifi base0

-- 最終的な定理
allDivSeqInfFalse : (n:Nat)
  -> any unLimited (allDivSeq (n+n+n) 0) = False
allDivSeqInfFalse n = lvDown2 n 1 $ lvDown2 n 2 allDivSeqInfFalse'

```
.  
.  

