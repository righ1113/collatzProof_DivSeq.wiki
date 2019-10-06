証明では、整礎帰納法ライブラリを使う。  

```idris
makeLimitedDivSeq : (d : Nat) -> (n : Nat)
  -> ((z : Nat) -> (FirstLimited $ allDivSeq d z -> AllLimited $ allDivSeq d z))
    -> FirstLimited $ allDivSeq d n
makeLimitedDivSeq d n firstToAll = wfInd {P=(\z=>FirstLimited $ allDivSeq d z)} {rel=LT'} (step d firstToAll) n where
  step : (d : Nat) -> ((z : Nat) -> (FirstLimited $ allDivSeq d z -> AllLimited $ allDivSeq d z))
    -> (x : Nat) -> ((y : Nat) -> LT' y x -> FirstLimited $ allDivSeq d y)
      -> FirstLimited $ allDivSeq d x
  step _ _          Z     _  = IsFirstLimited10                                     -- 6*<0>+3 = 3
  step _ firstToAll (S x) rs with (mod3 x)
    -- 0 mod 9
    step _ firstToAll (S (Z     + Z     + Z))     rs | ThreeZero = IsFirstLimited01 -- 6*<1>+3 = 9
    step _ firstToAll (S ((S j) + (S j) + (S j))) rs | ThreeZero = ?rhs2
    -- 6 mod 9
    step _ firstToAll (S (S (j + j + j)))     rs | ThreeOne
      = (IsFirstLimited09 j . firstToAll j) (rs j $ lteToLt' $ lte18t15 j)
    -- 3 mod 9
```

- `S`は自然数に`+1`する関数です。`Z`は`0`である。
- `LTE x y`は、`x≦y`の意味である。
- `(x : A ** P x)`は、`P(x)`である、`A`型の`x`が存在する、という意味である。

