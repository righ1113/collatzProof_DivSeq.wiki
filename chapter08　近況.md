
<br />
<br />
<br />
  
最新の Idris の証明について説明します。  

## 整礎帰納法やめた
使わなくても良くなったので、やめました。  

## all から first が得られる仕組み
コンストラクタ `IsFirstLimitedxx` は、`all -> first` の形になっています。  
これの仕組みを例を使って説明します。  
```haskell
allDivSeq Z = [[1, 4], [2, -4] `dsp` [3,2,3,4], [3, 0, -4] `dsp` [2,3,1,1,5,4], [4, -4] `dsp` [1,1,1,5,4], [1, -2] `dsp` [6], [3, -1, -2] `dsp` [1,1,2,1,4,1,3,1,2,3,4]] -- 6*<0>+3 = 3`
```
`allDivSeq 0`(コラッツ値は3)では、コラッツ値3の他に、コラッツ値45, 81, 15, 21, 39 が格納されています。  
もし オール`Limited All allDivSeq Z` が真ならば、`first 3` だけでなく `first 45` `first 81` `first 15` `first 21` `first 39` も真になります(格納されているので)。  
この仕組みを背景に、`IsFirstLimitedxx` は定義されています。  

## いつもの場合分け
いつもの14パターンの場合分けをおこなっています。  

## Stream の base case は必要ない
`Limited` の第二引数は `Stream` です。なのでこれの case split 時に、base case は必要ないです。  
base case を証明する必要がないのでこれは、次の項目と合わせて、決め手級に効いています。  

## n -> all n が手に入る
再帰で `(makeLimitedDivSeq xs)` が使えます。これを `IsFtoA` に渡すと、なんと `n -> all n` が手に入ります。  
あとは、好きな `k` を入れた `all k` を `IsFirstLimitedxx` に渡せば証明完了です。  

<br />
<br />
<br />
  
