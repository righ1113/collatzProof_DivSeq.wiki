.  
.  
# from ProofColDivSeqBase.idr

## postulate infiniteDescent
```idris
postulate infiniteDescent :
  ((n:Nat) -> P (S n) 2 -> (m ** (LTE (S m) (S n), P m 2)))
    -> any unLimited $ allDivSeq Z 2 = False
      -> any unLimited $ allDivSeq (n+n+n) 2 = False
```
InfiniteDescent.thyで証明したからOK  
## postulate base0
```idris
postulate base0 : any unLimited $ allDivSeq Z 2 = False
```
BaseLog0.txtより、保証されるからOK  
# from ProofColDivSeqLvDown.idr

## postulate dspCut
```idris
postulate dspCut : Any (Not . Limited) (map ([a,b] `dsp`) xs)
  -> Any (Not . Limited) xs
```
`dsp`を削っても、割数列の無限性に影響を与えないからOK  
`dsp2Cut`も同様。  

## postulate defini3
```idris
postulate defini3 : (x, lv:Nat)
  -> Either (Any (Not . Limited) $ allDivSeq x lv)
    (Either (Any (Not . Limited) $ allDivSeq (divNatNZ ((x+7)*3) 4 SIsNotZ) lv)
      (Either (Any (Not . Limited) $ allDivSeq (x*6+3) lv)
        (Either (Any (Not . Limited) $ allDivSeq (x*3+6) lv)
          (Either (Any (Not . Limited) $ allDivSeq (divNatNZ ((x+1)*3) 2 SIsNotZ) lv)
            (Either (Any (Not . Limited) $ allDivSeq (x*12+9) lv)
              (Either (Any (Not . Limited) $ allDivSeq (divNatNZ ((x+3)*3) 8 SIsNotZ) lv)
                      (Any (Not . Limited) $ allDivSeq (divNatNZ (x `minus` 21) 64 SIsNotZ) lv)))))))
    -> (Any (Not . Limited) $ allDivSeq x (S lv))
```
対偶を取れば手で証明できる。  
`defini0`も同様。  

## postulate lvDown
```idris
postulate lvDown : (n, lv:Nat) -> P n lv -> P n (pred lv)
```
ProofColDivSeqLvDown.idrで`lvDown'`を証明したからOK  

# from sub0xxxxx.idr
## postulate b18x3To3x'
```idris
postulate b18x3To3x' :
  (k:Nat) -> P (S (plus (plus (plus k k) (plus k k)) (plus k k))) 1 -> P k 2
```
[chapter08](chapter08　レベル0のallDivSeqは、全て有限項)の「十分条件1つ目」の表よりOK  
以下14個も同様。  
# from ProofColDivSeqMain.idr
## 無し
.  
.  
