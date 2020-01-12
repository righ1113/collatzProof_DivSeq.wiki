<br />
<br />
<br />

## divSeq
`divSeq t`は、`6t+3`をコラッツ値として、`6t+3`の完全割数列を返す関数である。  
`CoList`を使うことにより、有限長／無限長どちらも取りうる。  

```idris
divSeq : Nat -> CoList Integer
divSeq n = divSeq' (S (S (S (n+n+n+n+n+n)))) (S (S (S (n+n+n+n+n+n)))) where
  divSeq' : Nat -> Nat -> CoList Integer
  divSeq' n     Z     = []
  divSeq' Z     (S k) = []
  divSeq' (S n) (S k) with (parity n)
    divSeq' (S (S (j + j))) (S k) | Odd  = divSeq' (S j) k --実際はここへは来ない
    divSeq' (S (j + j))     (S k) | Even =
      map toIntegerNat
        (unfoldr (\b => if b <= 1 then Nothing
                                  else Just (countEven (b*3+1) (b*3+1) 0) ) (S (j + j)))
```

<br />
<br />
<br />

## allDivSeq
`allDivSeq t`は、`6t+3`をコラッツ値として、`6t+3`の完全割数列及び、  
`6t+3`の全ての拡張完全割数列を返す関数である。  

<br />
<br />
<br />

## FirstLimitedとAllLimited
`allDivSeq`を引数に取る述語`FirstLimited`と`AllLimited`については、  
[chapter08](chapter08　値コンストラクタの正当性)で説明する。  

<br />
<br />
<br />
