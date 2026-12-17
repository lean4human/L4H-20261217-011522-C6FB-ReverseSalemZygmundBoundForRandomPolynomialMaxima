# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 524 and the reverse Salem–Zygmund bound for random polynomial maxima

## Original statement

    For positive integers $n$, let
    
    $$
    M_n(t)=\max_{x\in[-1,1]}\left|\sum_{k=1}^{n}(-1)^{\varepsilon_k(t)}x^k\right|.
    $$
    
    With all coefficient weights equal to one, Salem and Zygmund's equation (6.1.7) bounds the following normalized lower limit from above by $\pi/\sqrt{8}$. Does the reverse inequality hold for Lebesgue-almost every $t\in(0,1)$?
    
    $$
    \liminf_{n\to\infty}\frac{M_n(t)}
      {\sqrt{(n+1)/\log\log(n+1)}}\ge \frac{\pi}{\sqrt{8}}.
    $$
    
    The denominator uses $n+1$, the number of coefficients in the source's polynomial, and is evaluated for $n\ge2$. Dropping the constant sign term changes the maximum by at most one and preserves this lower limit.

## Source or original work

    Raphaël Salem and Antoni Zygmund, 1954, Chapter VI, section 1, page 301, the sentence following equation (6.1.7).

## Definitions and assumptions

    For $t\in(0,1)$, write $t=\sum_{k=1}^{\infty}\varepsilon_k(t)2^{-k}$, where $\varepsilon_k(t)\in\{0,1\}$. Use the terminating binary expansion at dyadic rationals, a set of Lebesgue measure zero. For a fixed $t$, every degree uses the same sequence of signs $(-1)^{\varepsilon_k(t)}$. Almost everywhere refers to Lebesgue measure restricted to $(0,1)$. All logarithms are natural.
