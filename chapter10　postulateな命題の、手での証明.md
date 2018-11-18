.  
.  
# from ProofColDivSeqBase
## postulate infiniteDescent
InfiniteDescent.thyで証明したからOK  
## postulate base0
BaseLog0.txtより、保証されるからOK  
# from ProofColDivSeqLvDown
## postulate any1
InfiniteDescent.thyで証明したからOK  
## postulate changeA
関数(allDivSeqA n lv)を展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  
以下6個も同様。  
## postulate changeA0
関数(allDivSeqA n 0)を展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  
以下6個も同様。  
## postulate unfold3
関数allDivSeq x lvを展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  
## postulate unfold0
関数allDivSeq x 0を展開している。  
前方を削っても、割数列の無限性に影響を与えないからOK  
## postulate lvDown
ProofColDivSeqLvDown.idrでlvDown'を証明したからOK  
# from sub0xxxxx
## postulate b18x3To3x'
[chapter08](chapter08　レベル0のallDivSeqは、全て有限項)の「十分条件1つ目」の表よりOK  
以下14個も同様。  
# from ProofColDivSeqMain
## postulate aDSFalse
anyがFalseなら、全ての要素がFalseなのでOK  
.  
.  
