# image
![画像](img/divSeq_allFiles2.jpg "全体像")  
.  
.  

# other
## Extension.egi
* 定理4-1
```idris
あるコラッツ値（一度コラッツ操作したものをα）から
・1回拡張star変換したものを、複数回拡張コラッツ操作すると、αに戻る  
```
の証明である。Egisonを使っている。  

.  
.  

# Idris
## ProofColDivSeqBase.idr
* ベースとなる部分を作っている。divSeqなど  

## ProofColDivSeqMain.idr
* メインの処理である。整礎帰納法を使って、14パターンの場合分けと証明をおこなっている。  

## ProofColDivSeqPostulate.idr
* postulateな命題1個を置いている。  

## Sub02...~Sub14....idr
* メイン関数の14パターンの場合分けを1ファイルずつ分担処理している。  
これらのファイルは、技術的な理由により、コードがきたない。  
.  
.  
