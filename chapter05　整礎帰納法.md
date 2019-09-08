証明では、無限降下法を変形した、以下の定理を使う。  
### 定理6-1
```idris
postulate infiniteDescent0 :
  ((n:Nat) -> (Not . P) (S n) -> (m ** (LTE (S m) (S n), (Not . P) m)))
    -> P Z
      -> P n
```

- `S`は自然数に`+1`する関数です。`Z`は`0`である。
- `LTE x y`は、`x≦y`の意味である。
- `(x : A ** P x)`は、`P(x)`である、`A`型の`x`が存在する、という意味である。

この定理は、定理証明支援系Isabelleで証明をおこなった。  
Isabelleには、sledgehammerという強力な自動証明コマンドがある。  
