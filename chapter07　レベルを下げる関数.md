## Falseの場合（無限項が存在しない）
`False`の場合は易しい。  
```idris
ProofColDivSeqMain.idrより
lvDown2 : (n, lv:Nat)
  -> All Limited (allDivSeq (n+n+n) lv)
    -> All Limited (allDivSeq (n+n+n) (pred lv)) -- predは-1する関数
```
・`lv=0`の場合は、`pred 0 = 0`なので、引数をそのまま返せば良い。  
・`lv=(S lv)`の場合は、`allDivSeq`の定義より、  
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
レベルを下げることができる。  
.  
.  
## Trueの場合（無限項が存在する）
`True`の場合は少し厄介である。  
```idris
ProofColDivSeqLvDown.idrより
  lvDown' : (n, lv:Nat) -> Any (Not . Limited) $ allDivSeq n lv
                        -> Any (Not . Limited) $ allDivSeq n (pred lv)

```
・`lv=0`の場合は、`pred 0 = 0`なので、引数をそのまま返せば良い。  
・`lv=(S lv)`の場合は、`allDivSeq`の定義より、  
  
### (A)allDivSeq x lvに無限項があった場合  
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
### (B)それ以外（例えばallDivSeqDに無限項があった場合）
```idris
  allDivSeq x (S lv) = allDivSeq x lv　　　　　　allDivSeq x lv = allDivSeq x (pred lv)
                    ++ allDivSeqA x lv                        ++ allDivSeqA x (pred lv)
                    ++ allDivSeqB x lv                        ++ allDivSeqB x (pred lv)
                    ++ allDivSeqC x lv　　　　　　　　　　　　   ++ allDivSeqC x (pred lv)
                    ++ allDivSeqD x lv  ★――――――――――――――――→   ++ allDivSeqD x (pred lv)★？
                    ++ allDivSeqE x lv      　　　　           ++ allDivSeqE x (pred lv)
                    ++ allDivSeqF x lv      　　　　           ++ allDivSeqF x (pred lv)
                    ++ allDivSeqG x lv                        ++ allDivSeqG x (pred lv)
```
`allDivSeqD`の定義は以下である。  
```idris
  allDivSeqD : Nat -> Nat -> List (Maybe (CoList Integer))
  allDivSeqD x Z =
    if (modNatNZ (x+1) 2 SIsNotZ) == 0 && (modNatNZ (modNatNZ (x+1) 2 SIsNotZ) 2 SIsNotZ) == 1
      then [[3,-2] `dsp` (Just (divSeq (divNatNZ ((x+1)*3) 2 SIsNotZ)))]
      else []
  allDivSeqD x (S lv) =
    if (modNatNZ (x+1) 2 SIsNotZ) == 0
      then map ([3,-2] `dsp`) $ allDivSeq (divNatNZ ((x+1)*3) 2 SIsNotZ) (S lv)
      else []
```
`Z`の時は、`pred`の性質より、引数と戻りが同じになるので、引数をそのまま返せば良い。  
`(S lv)`で、else節は空リストですが、これは無限項である事と矛盾あうる。then節だけを考えれば良い。  
then節では頭に`map ([3,-2] `dsp`) $`が付いているが、これの有無は、割数列の無限性に影響しないので、外す。  
よって、  
```idris
allDivSeq (divNatNZ ((x+1)*3) 2 SIsNotZ) (S lv)　★――――――――――――→　allDivSeq (divNatNZ ((x+1)*3) 2 SIsNotZ) lv　★
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　ここで
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　lvDown'
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　を使う！
だからallDivSeqD x (pred lv)にも無限項は存在する！
```
`lvDown'`の定義中に、`lvDown'`を使うのである。  
引数が`lv`から`(S lv)`になって1段下がっているので、1段上の`lvDown'`を使う事が許される。  
AgdaやIdrisでは基本のテクニックである。  
.  
.  
