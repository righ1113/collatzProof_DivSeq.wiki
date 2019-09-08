## divSeq
`divSeq x`は、`x`をコラッツ値として、通常（全ての要素が正）の割数列を返す関数である。  
`CoList`を使うことにより、有限項／無限項どちらも取りうる。  

```idris
divSeq : Nat -> CoList Integer
divSeq n = divSeq' n n
  where
    divSeq' : Nat -> Nat -> CoList Integer
    divSeq' n     Z     = []
    divSeq' Z     (S k) = []
    divSeq' (S n) (S k) with (parity n)
      divSeq' (S (S (j + j))) (S k) | Odd  = divSeq' (S j) k
      divSeq' (S (j + j)    ) (S k) | Even =
        map toIntegerNat
          (unfoldr (\b => if b <= 1 then Nothing
                                    else Just (countEven (b*3+1) (b*3+1) 0) ) (S (j + j)))
```

- `divSeq 0`は、空コリストを返す。  
- それ以外の偶数は、因数2を落とした奇数の割数列を返す。  
- 奇数の時は、対応した割数列を返す。  

.  
.  
