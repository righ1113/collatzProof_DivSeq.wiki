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