証明では、無限降下法を変形した、以下の定理を使います。  
### 定理6-1
```idris
((n:Nat) -> P (S n) -> (m ** (LTE (S m) (S n), P m)))
  -> Not (P Z)
    -> Not (P n)
```

- Sは自然数に+1する関数です。Zは0です。
- LTE x yは、x≦yの意味です。
- (x : A ** P x)は、P(x)が真である、型Aのxが存在する、という意味です。

この定理は、定理証明支援系Isabelleで証明しました。  
Isabelleには、sledgehammerという強力な自動証明コマンドがあります。  
