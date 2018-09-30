## Falseの場合（無限項が存在しない）
Falseの場合は易しいです。  
```idris
ProofColDivSeqMain.idrより
lvDown2 : (n, lv:Nat)
  -> any unLimited (allDivSeq (n+n+n) lv) = False
    -> any unLimited (allDivSeq (n+n+n) (pred lv)) = False -- predは-1する関数
```
・lv=0の場合は、pred 0 = 0なので、引数をそのまま返せば良いです。  
・lv=(S lv)の場合は、allDivSeqの定義より、  
```idris
  allDivSeq x (S lv) = allDivSeq x lv　 ┓――――――――――――――――――――→ allDivSeq x lv
                    ++ allDivSeqA x lv　┃　　　　　　　　　　　　　　ロ　レベルが一つ下がったallDivSeqにも無限項は無い
                    ++ allDivSeqB x lv　┃イ
                    ++ allDivSeqC x lv　┃全てに無限項が無いから
                    ++ allDivSeqD x lv　┃
                    ++ allDivSeqE x lv　┃
                    ++ allDivSeqF x lv　┃
                    ++ allDivSeqG x lv　┛
```
レベルを下げることができます。  
.  
.  
## Trueの場合（無限項が存在する）
Trueの場合は少し厄介です。  
```idris
ProofColDivSeqLvDown.idrより
  lvDown' : (n, lv:Nat) -> myAny (\t => not (limited t)) $ allDivSeq n lv = True
                        -> myAny (\t => not (limited t)) $ allDivSeq n (pred lv) = True

```
・lv=0の場合は、pred 0 = 0なので、引数をそのまま返せば良いです。  
・lv=(S lv)の場合は、allDivSeqの定義より、  
  
(A)allDivSeq x lvに無限項があった場合  
```idris
  allDivSeq x (S lv) = allDivSeq x lv　 ★――――――――――――――――――――→ ★　allDivSeq x lv
                    ++ allDivSeqA x lv　　　　　　　　　　　レベルが一つ下がったallDivSeqにも★無限項はある
                    ++ allDivSeqB x lv
                    ++ allDivSeqC x lv
                    ++ allDivSeqD x lv
                    ++ allDivSeqE x lv
                    ++ allDivSeqF x lv
                    ++ allDivSeqG x lv
```
(B)それ以外（例えばallDivSeqCに無限項があった場合）
```idris
  allDivSeq x (S lv) = allDivSeq x lv　　　　　　allDivSeq x lv = allDivSeq x (pred lv)
                    ++ allDivSeqA x lv                        ++ allDivSeqA x (pred lv)
                    ++ allDivSeqB x lv                        ++ allDivSeqB x (pred lv)
                    ++ allDivSeqC x lv　★――――――――――――――――→   ++ allDivSeqC x (pred lv)　　★
                    ++ allDivSeqD x lv      ここで             ++ allDivSeqD x (pred lv)
                    ++ allDivSeqE x lv      lvDown'           ++ allDivSeqE x (pred lv)
                    ++ allDivSeqF x lv      を使う！           ++ allDivSeqF x (pred lv)
                    ++ allDivSeqG x lv                        ++ allDivSeqG x (pred lv)
　　　　　　　　　　　　　　　　　　　　　　　だからallDivSeqC x (pred lv)にも無限項は存在する！
```
lvDown'の定義中に、lvDown'を使うのです。  
引数がlvからZ, (S lv)になって1段下がっているので、1段上のlvDown'を使う事が許されます。  
AgdaやIdrisでは基本のテクニックです。  
.  
.  
