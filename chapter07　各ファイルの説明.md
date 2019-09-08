# image
![画像](img/divSeq_allFiles.jpg "全体像")  
.  
.  

# other
## Extension.egi
* 定理4-1
```idris
あるコラッツ値（一度コラッツ操作したものをα）から
・1回star変換したものを、2回拡張コラッツ操作すると、αに戻る  
・2回star変換したものを、3回拡張コラッツ操作すると、αに戻る  
・3回star変換したものを、4回拡張コラッツ操作すると、αに戻る  
```
の証明である。Egisonを使っている。  

## InfiniteDescent.thy
* 無限降下法の証明である。  
Isabelleを使っている。  

.  
.  

# Idris
## ProofColDivSeqBase.idr
* ベースとなる部分を作っている。divSeqなど  

## ProofColDivSeqMain.idr
* メインの処理である。無限降下法を使って、15パターンの場合分けと証明をおこなっている。  

## ProofColDivSeqPostulate.idr
* postulateな命題10個を置いている。  

## ProofColDivSeqPostuProof.idr
* postulateだったが、証明できた命題を置いている。  

## Sub01...~Sub15....idr(s)
* メイン関数の15パターンの場合分けを1ファイルずつ分担処理している。  
これらのファイルは、技術的な理由により、コードがきたない。  
.  
.  
