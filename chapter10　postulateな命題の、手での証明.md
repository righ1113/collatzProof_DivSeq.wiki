.  
.  
# from ProofColDivSeqBase

## postulate unLimited
```idris
namespace p
  postulate unLimited : Maybe (CoList Integer) -> Bool
{--
  unLimited Nothing          = False
  unLimited (Just [])        = False
  unLimited (Just (_ :: xs)) = unLimited (Just xs)
--}
```
（CoListが有限項か計る関数）  
部分関数にすれば定義できるので問題ない  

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
# from ProofColDivSeqLvDown
## postulate any1
```idris
postulate any1 : (pp:a->Bool) -> (xs, ys:List a)
  -> myAny pp (xs ++ ys) = myAny pp xs || myAny pp ys
```
InfiniteDescent.thyで証明したからOK  
## postulate changeA
```idris
postulate changeA : (x, lv:Nat) -> (myAny (\t => not (limited t)) (allDivSeqA n lv) = True)
  -> (myAny (\t => not (limited t)) (allDivSeq (divNatNZ ((x+7)*3) 4 SIsNotZ) lv) = True)
```
関数(allDivSeqA n lv)を展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  
以下6個も同様。  
## postulate changeA0
```idris
postulate changeA0 : (x:Nat) -> (myAny (\t => not (limited t)) (allDivSeqA n 0) = True)
  -> (myAny (\t => not (limited t)) [Just (divSeq (divNatNZ ((x+7)*3) 4 SIsNotZ))] = True)
```
関数(allDivSeqA n 0)を展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  
以下6個も同様。  
## postulate unfold3
```idris
postulate unfold3 : (x, lv:Nat) -> (myAny (\t => not (limited t)) $ allDivSeq x lv = True) =
  Either (myAny (\t => not (limited t)) $ allDivSeq x (pred lv) = True)
    (Either (myAny (\t => not (limited t)) $ allDivSeq (divNatNZ ((x+7)*3) 4 SIsNotZ) (pred lv) = True)
      (Either (myAny (\t => not (limited t)) $ allDivSeq (x*6+3) (pred lv) = True)
        (Either (myAny (\t => not (limited t)) $ allDivSeq (x*3+6) (pred lv) = True)
          (Either (myAny (\t => not (limited t)) $ allDivSeq (divNatNZ ((x+1)*3) 2 SIsNotZ) (pred lv) = True)
            (Either (myAny (\t => not (limited t)) $ allDivSeq (x*12+9) (pred lv) = True)
              (Either (myAny (\t => not (limited t)) $ allDivSeq (divNatNZ ((x+3)*3) 8 SIsNotZ) (pred lv) = True)
                      (myAny (\t => not (limited t)) $ allDivSeq (divNatNZ (x `minus` 21) 64 SIsNotZ) (pred lv) = True)))))))
```
関数allDivSeq x lvを展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  
## postulate unfold0
```idris
postulate unfold0 : (x:Nat) -> (myAny (\t => not (limited t)) $ allDivSeq x 0 = True) =
  Either (myAny (\t => not (limited t)) $ [Just (divSeq x)] = True)
    (Either (myAny (\t => not (limited t)) $ [Just (divSeq (divNatNZ ((x+7)*3) 4 SIsNotZ))] = True)
      (Either (myAny (\t => not (limited t)) $ [Just (divSeq (x*6+3))] = True)
        (Either (myAny (\t => not (limited t)) $ [Just (divSeq (x*3+6))] = True)
          (Either (myAny (\t => not (limited t)) $ [Just (divSeq (divNatNZ ((x+1)*3) 2 SIsNotZ))] = True)
            (Either (myAny (\t => not (limited t)) $ [Just (divSeq (x*12+9))] = True)
              (Either (myAny (\t => not (limited t)) $ [Just (divSeq (divNatNZ ((x+3)*3) 8 SIsNotZ))] = True)
                      (myAny (\t => not (limited t)) $ [Just (divSeq (divNatNZ (x `minus` 21) 64 SIsNotZ))] = True)))))))
```
関数allDivSeq x 0を展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  

## postulate lvDown
```idris
postulate lvDown : (n, lv:Nat) -> P n lv -> P n (pred lv)
```
ProofColDivSeqLvDown.idrでlvDown'と  
ProofColDivSeqMain.idrでlvDown2  
を証明したからOK  

# from sub0xxxxx
## postulate b18x3To3x'
```idris
postulate b18x3To3x' :
  (k:Nat) -> P (S (plus (plus (plus k k) (plus k k)) (plus k k))) 1 -> P k 2
```
[chapter08](chapter08　レベル0のallDivSeqは、全て有限項)の「十分条件1つ目」の表よりOK  
以下14個も同様。  
# from ProofColDivSeqMain
## postulate aDSFalse
```idris
postulate aDSFalse : (x, lv:Nat)
  -> any unLimited (allDivSeq x lv
                ++ allDivSeqA x lv
                ++ allDivSeqB x lv
                ++ allDivSeqC x lv
                ++ allDivSeqD x lv
                ++ allDivSeqE x lv
                ++ allDivSeqF x lv
                ++ allDivSeqG x lv) = False
    -> any unLimited (allDivSeq x lv) = False
```
anyがFalseなら、全ての要素がFalseなのでOK  
.  
.  
