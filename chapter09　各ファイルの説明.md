# image
![画像](img/divSeq_allFiles.jpg "全体像")  
.  
.  

# other
## BaseLog0.txt
* 「レベル2の、コラッツ値0の割数列は、全て有限項」の実行結果である。  
```idris
    any unLimited $ allDivSeq Z 2 = False
```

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
* ベースとなる部分を作っている。allDivSeqなど  

## ProofColDivSeqLvDown.idr
* レベルを下げる関数の定義・証明をおこなっている。  

## ProofColDivSeqMain.idr
* メインの処理である。無限降下法を使って、15パターンの場合分けと証明をおこなっている。  

## ProofColDivSeqPostulate.idr
* postulateな命題<s>37個</s>23個を置いている。  

## Sub01...~Sub15....idr(s)
* メイン関数の15パターンの場合分けを1ファイルずつ分担処理している。  
これらのファイルは、技術的な理由により、コードがきたない。  
.  
.  
