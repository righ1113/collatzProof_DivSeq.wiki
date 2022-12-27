
<br />
<br />
<br />

最新の Idris の証明について説明します。  

## First・All の名称変更
First → Single 、 All → Exts に名称変更しました。  

## exts から single が得られる仕組み
コンストラクタ `IsSingleLimitedxx` は、`exts -> single` の形になっています。  
これの仕組みを例を使って説明します。  
```haskell
allDivSeq Z = [[2, -4] `dsp` [3,2,3,4], [3, 0, -4] `dsp` [2,3,1,1,5,4], [4, -4] `dsp` [1,1,1,5,4], [1, -2] `dsp` [6], [3, -1, -2] `dsp` [1,1,2,1,4,1,3,1,2,3,4]] -- 6*<0>+3 = 3`
```
`allDivSeq 0`(コラッツ値は3)では、コラッツ値45, 81, 15, 21, 39 が格納されています。  
ここで `single 3` とは、コラッツ値3 が 1 に辿り着くことを、`exts 3` とはコラッツ値45, 81, 15, 21, 39 が 1 に辿り着くことを意味します。  
もし `exts 3 = Limited Exts allDivSeq 0` が真ならば、 `single 45` `single 81` `single 15` `single 21` `single 39` も真になります(格納されているので)。  
この仕組みを背景に、`IsSingleLimitedxx` は定義されています。  

## いつもの場合分け
いつもの14パターンの場合分けをおこなっています。  

## Stream の base case は必要ない
`Limited` の第二引数は `Stream` です。なのでこれの case split 時に、base case は必要ないです。  
base case を証明する必要がないのでこれは、次の項目と合わせて、決め手級に効いています。  
（そして `Limited` を `codata` にしています）  

## n -> single n -> exts n が手に入る
相互再帰により、 `n -> single n -> exts n (singleToExts)` が手に入ります。  
あとは、  
```haskell
= IsSingleLimitedxx qs j $ singleToExts qs j $ rs j $ lteToLt' $ ltexx j
```
とすれば証明完了です。  

## 蛇足
以前は `divSeq x` を `allDivSeq x` に含めていました。  
そのため、以下のようなコンストラクタを定義することができます。  
```haskell
  IsFirstLimited99 : (q : Stream Unit) -> (l : Nat)
    -> Limited All q (ProofColDivSeqBase.allDivSeq l) l
      -> Limited First (()::q) (ProofColDivSeqBase.allDivSeq l) l

  IsFtoA : (q : Stream Unit) -> ((n : Nat) -> Limited First q (ProofColDivSeqBase.allDivSeq n) n)
    -> ((k : Nat) -> Limited All q (ProofColDivSeqBase.allDivSeq k) k)
```
するとコラッツ予想が1行で証明できてしまいます。  
```haskell
makeLimitedDivSeq : (q : Stream Unit) -> (x : Nat) -> Limited First q (B.allDivSeq x) x
makeLimitedDivSeq (()::qs) x = IsFirstLimited99 qs x $ IsFtoA qs (makeLimitedDivSeq qs) x
```
これは明らかにおかしいと思ったので、  
`divSeq x` を `allDivSeq x` から削除して、  
上2つのコンストラクタを定義できないようにしました。  

## 最後に
この定理証明が厳密な数学的証明になってないとしても、  
証明に `codata` や `Stream` が必要だった事から、一つの疑念が浮かぶ。  
すなわち、「コラッツ予想は、通常の数学では証明できないのではないか」と。  

ポール・エルデシュ氏の「数学はまだこの種の問題に対する用意ができていない」  
という言葉が思い起こされる。  

## ほんとうの最後に
懸案の十分条件が証明できたので、ノーマルな方法で定理証明できた。  
自分の定理証明は、「複雑に織り込まれた帰納法」であると言える。  
最終的に `codata` や `Stream` を使わなかった事から、通常の数学での別証明もあるのかもしれない。  

<br />
<br />
<br />

