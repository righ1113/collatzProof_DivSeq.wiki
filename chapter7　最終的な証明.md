## 土台
無限降下法です。  
証明されるのは、レベル2の割数列が全て有限項である事です。  
```idris

P : Nat -> Nat -> Type
P n lv = any unLimited $ allDivSeq (n+n+n) lv = True

postulate infiniteDescent :
  ((n:Nat) -> P (S n) 2 -> (m ** (LTE (S m) (S n), P m 2)))
    -> any unLimited $ allDivSeq Z 2 = False
      -> any unLimited $ allDivSeq n 2 = False

```

## 十分条件1つ目
レベル2の、1以上のコラッツ値cに無限項の割数列があるならば、それより小さいc'にも、無限項の割数列が存在する、です。
```idris
  ((n:Nat) -> P (S n) 2 -> (m ** (LTE (S m) (S n), P m 2)))
```
コラッツ値がcである無限項の割数列を仮定して、コラッツ値が小さくなるようなstar変換を施します。  
このときレベルが変わるので、レベルを下げる関数を使って、レベルを2に統一します。  
場合分けで証明します。  
各変換|変換関数|変換前|変換後|処置
|:---|:---|:---|:---|:---
3 mod 9|
A[6,-4]|y=4x/3-7|x=3+9t|y=3(4t-1)|t=0は禁止する
B[1,-2]|y=x/6-1/2|x=3+9t|y=3t/2|t:奇数は禁止する
6 mod 9|
C[4,-4]|y=x/3-2|x=6+9t|y=3t|問題なし
D[3,-2]|y=2x/3-1|x=6+9t|y=3(2t+1)|問題なし
0 mod 9|
E[2,-4]|y=x/12-3/4|x=9t|y=(3/4)(t-1)|t-1が4の倍数でない時禁止する
F[5,-2]|y=8x/3-3|x=9t|y=3(8t-1)|t=0は禁止する
___
## 十分条件2つ目
レベル2の、コラッツ値0の割数列は、全て有限項です。
```idris
    any unLimited $ allDivSeq Z 2 = False
```
これは、実際にプログラムで計算できるので、実行して確認しました。  
ProofColDivSeqBaseLog0.txtを参照してください。  


