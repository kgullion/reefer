For use in the `expr!` macro of your algebra.

# Expressions & Operators
- `*` Geometric product
- `^` Exterior (wedge) product
- `|` Inner product (contraction)
- `&` Regressive product (meet)

## Methods
- `.reverse()` -- reversion involution
- `.conjugate()` -- grade involution (negates odd grades)
- `.automorphism()` -- main involution (negates grades ≡ 2,3 mod 4)
- `.dual()` -- right dual with respect to pseudoscalar
- `.complement()` -- orthogonal complement
- `.sandwich(target)` -- `a * target * a.reverse()` shortcut
- `.exp()` -- multivector exponential (sums by grades when applicable)
- `.sqrt()` -- principal square root where defined
- `.norm_squared()` -- returns scalar squared norm
- `.left_contract(rhs)`, `.right_contract(rhs)` -- contractions

See tests in `tests/smoke.rs` for end‑to‑end examples of each.
