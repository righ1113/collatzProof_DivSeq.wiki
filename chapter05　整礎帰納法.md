<br />
<br />
<br />

証明では、整礎帰納法ライブラリ`wfInd`, `step`を使う。  

```idris
makeLimitedDivSeq : (d : Nat) -> (n : Nat)
  -> ((z : Nat) -> (FirstLimited $ allDivSeq d z -> AllLimited $ allDivSeq d z))
    -> FirstLimited $ allDivSeq d n
makeLimitedDivSeq d n firstToAll = [★1]wfInd {P=(\z=>FirstLimited $ allDivSeq d z)} {rel=LT'} (step d firstToAll) n where
  [★2]step : (d : Nat) -> ((z : Nat) -> (FirstLimited $ allDivSeq d z -> AllLimited $ allDivSeq d z))
    -> (x : Nat) -> ((y : Nat) -> [★3]LT' y x -> FirstLimited $ allDivSeq d y)
      -> FirstLimited $ allDivSeq d x
  step _ _          Z     _  = IsFirstLimited10                                     -- 6*<0>+3 = 3
  step _ firstToAll (S x) rs with (mod3 x)
    -- 0 mod 9
    step _ firstToAll (S (Z     + Z     + Z))     rs | ThreeZero = IsFirstLimited01 -- 6*<1>+3 = 9
    step _ firstToAll (S ((S j) + (S j) + (S j))) rs | ThreeZero = ?rhs2
    -- 6 mod 9
    step _ firstToAll (S (S (j + j + j)))     rs | ThreeOne
      = [★4](IsFirstLimited09 j . firstToAll j) (rs j $ lteToLt' $ lte18t15 j)
    -- 3 mod 9
          ...
```

- `S`は自然数に`+1`する関数である。`Z`は`0`である。  
- [★1]`wfInd`は整礎帰納法の大元の関数である。これに`step`を渡す。  
- [★2]`step`はユーザーが実装する関数である。  
型が`((y : Nat) -> LT' y x -> P y)`である関数`rs`を使うことができる。  
- [★3]`LT' y x`は、`y < x`の意味である。  
- [★4]各場合分けにおいて、  
関数`rs`に`LT' y x`の証明を渡して`P y`を得る。  
そこに`firstToAll`と`IsFirstLimited**`を適用して、`P x`を得る。  

<br />
<br />
<br />
