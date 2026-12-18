# Large gaps in an infinite bounded-second-difference prime chain

If an infinite admissible chain exists at bound $b$, then after every starting index it has arbitrarily long strings of consecutive gaps exceeding any prescribed fixed size. Lean checks this implication for the exact prime-chain hypotheses. [Proof](LargeGapRuns.lean)

For every integer $n\ge2$, the integers $n!+2$ through $n!+n$ are composite, since $d$ divides $n!+d$ for $2\le d\le n$. An increasing infinite prime sequence starting below this window must jump from at most $n!+1$ to at least $n!+n+1$, giving a gap of at least $n$. Choose $n$ large enough that the jump occurs after the desired index. An infinite bounded-second-difference chain changes its gap by at most $b$ at each step. A gap of at least $K+bL$ guarantees that the next $L$ gaps, counting the original one, are at least $K$.

The factorial-window lemma also checks that $8$ and $9$ are composite at $n=3$. Lean 4.35.0 with --trust=0 checks both declarations with propext, Classical.choice, and Quot.sound. [Infinite sequence and frozen-chain bridge](InfiniteBranch.lean) · [Frozen target](https://github.com/lean4human/L4H-20261217-060546-BB32-FinitenessOfPrimeChainsWithBoundedSecondDifferences/blob/c8e683804101dc487b91e947db328c0559a33cfa/lean/targets/proposition/Target.lean)

The conclusion rules out bounded-gap continuations. The unrestricted question still requires excluding infinite chains that have large gaps.
