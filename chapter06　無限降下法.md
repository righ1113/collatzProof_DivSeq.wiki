証明では、無限降下法を変形した、以下の定理を使う。  
### 定理6-1
```idris
postulate infiniteDescent0 :
  ((n:Nat) -> (Not . P) (S n) -> (m ** (LTE (S m) (S n), (Not . P) m)))
    -> P Z
      -> P n
```

- Sは自然数に+1する関数です。Zは0である。
- LTE x yは、x≦yの意味である。
- (x : A ** P x)は、P(x)が真である、型Aのxが存在する、という意味である。

この定理は、定理証明支援系Isabelleで証明をおこなった。  
Isabelleには、sledgehammerという強力な自動証明コマンドがある。  
