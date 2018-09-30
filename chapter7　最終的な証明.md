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
場合分けします。

## 十分条件2つ目
レベル2の、コラッツ値0の割数列は、全て有限項です。
```idris
    any unLimited $ allDivSeq Z 2 = False
```
これは、実際にプログラムで計算できるので、実行して確認しました。  
ProofColDivSeqBaseLog0.txtを参照してください。  


