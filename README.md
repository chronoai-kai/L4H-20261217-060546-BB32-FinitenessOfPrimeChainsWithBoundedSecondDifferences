# Finiteness of prime chains with bounded second differences

## Original statement

For every integer $b\ge1$, is there an integer $L\ge0$ such that every admissible list has length at most $L$?

## Source or original work

Esteban Crespi de Valldaura, OEIS A181437, revision thirty five. The starting primes and the bound on successive gap changes follow the entry and its search rule.

## Definitions and assumptions

For a positive integer $b$, call a finite list $p_0,\ldots,p_{t-1}$ admissible if it consists of strictly increasing primes, begins with $2,3$ and satisfies $|p_{i+2}+p_i-2p_{i+1}|\le b$ for every $0\le i<t-2$. Primes may be skipped. Length counts both starting terms.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Lengths of increasing prime sequences with bounded second differences

https://raw.githubusercontent.com/oeis/oeisdata/4061f521d552fb414d05d1b7d3d77ef55902cbfb/seq/A181/A181437.seq

File SHA-256: b4ec45d93b5aa3bc488e01625018cec15832a90c0ba7cec1b7bd88c6b532314e

Finiteness question, line 4

It is not known if the sequence remains finite for all n.
