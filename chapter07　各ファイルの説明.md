# image
![画像](img/divSeq_allFiles2.jpg "全体像")  

<br />
<br />
<br />

# other
## Extension.egi
定理4-1
```idris
あるコラッツ値（一度コラッツ操作したものをα）から
・1回拡張star変換したものを、複数回拡張コラッツ操作すると、αに戻る  
```
の証明である。Egisonを使っている。  

## Checkmate.thy
最終的な定理の参考証明である。Isabelleを使っている。  

<br />
<br />
<br />

# Idris
## ProofColDivSeqBase.idr
ベースとなる部分を作っている。divSeqなど  

## ProofColDivSeqMain.idr
メインの処理である。整礎帰納法を使って、14パターンの場合分けと証明をおこなっている。  

## ProofColDivSeqPostulate.idr
postulateな命題を置いていたが、全て証明したので、現在は空ファイルである。  

## Sub02...~Sub14....idr
メイン関数の14パターンの場合分けを1ファイルずつ分担処理している。  
命題は`a≦b`の形である。  
これらのファイルは、技術的な理由により、コードがきたない。  

<br />
<br />
<br />
