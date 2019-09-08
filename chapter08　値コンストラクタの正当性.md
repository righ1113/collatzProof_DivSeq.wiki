.  
.  
# from ProofColDivSeqBase.idr
## postulate infiniteDescent
```idris
postulate infiniteDescent0 :
  ((n:Nat) -> (Not . P) (S n) -> (m ** (LTE (S m) (S n), (Not . P) m)))
    -> P Z
      -> P n
```
InfiniteDescent.thyで証明したからOK  

# from sub0xxxxx.idr
## postulate b18x3To3x
```idris
-- 01 3(6x+1) --B[1,-2]--> 3x
postulate b18x3To3x :
  (k:Nat) -> (Not . P) (S (plus (plus (plus k k) (plus k k)) (plus k k))) -> (Not . P) k
```
コラッツ値`18x+3`に無限項が存在するならば、コラッツ値`3x`にも無限項が存在する、の意である。  
[chapter07](chapter07　divSeqは全て有限項)の「十分条件1つ目」の表よりOK  
以下8個も同様。  

# from ProofColDivSeqMain.idr
## 無し
.  
.  
