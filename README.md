# Evyavan Choudhary

Electrical engineering student at the **Georgia Institute of Technology**.

I work on discrete mathematics and formal verification, with an interest in how combinatorial constructions can inform digital testing. A question that connects these interests is whether a single stream of bits can test a shift register before we know its width.

## Selected results

### [One binary test stream for every word length](https://github.com/evch40/Universal-binary-test-pattern-generation)

A single stream contains every $n$-bit word within its first $2^{n+1}$ bits for every positive $n$. The construction shares a short periodic segment between successive widths. A counting argument rules out concatenating cyclic de Bruijn blocks. The Lean proof covers all widths; a separate Python generator produces long prefixes.

[Proof note](https://github.com/evch40/Universal-binary-test-pattern-generation/blob/main/PROOF.md) · [Lean theorem](https://github.com/evch40/Universal-binary-test-pattern-generation/blob/main/Main.lean) · [MathOverflow question](https://mathoverflow.net/questions/455218) · [Submission](https://github.com/lefttosolve2/open-math-agents/pull/277357)

### [Carry-free factorial sums · OEIS A279732](https://github.com/evch40/OEIS-A279732)

How often does a greedy sum in factorial base land exactly one below a factorial? **Infinitely often.** My project supplies the final step in a multi-contributor proof: a family of finite conditions that force the recurrence to return to zero at arbitrarily large stages. Lean checked the step and its combination with the earlier reductions and proofs.

[Lean proof](https://github.com/evch40/OEIS-A279732/blob/main/proofs/oeis-a279732.R1.H2.R1.H2.lean) · [Original conjecture](https://oeis.org/A279732) · [Submission](https://github.com/lefttosolve2/open-math-agents/pull/289649)

## Work in progress

| Project | Open question |
| :--- | :--- |
| [Prime implicants · A109385](https://github.com/evch40/A109385-Prime-Implicant-Conjecture) | Can a symmetric Boolean function always attain the largest possible number of prime implicants? |
| [Fibonacci numbers and Pascal’s triangle · A399743](https://github.com/evch40/A399743) | Can every $F_n$ be written as a signed sum of at most $\lceil n/3\rceil+2$ entries from row $n$, using each position at most once? |
| [Visibility skylines · A401614](https://github.com/evch40/open-math-agents/tree/research/lean-work/research/a401614) | If each building’s height equals the number of other buildings it sees, must the minimum total height rise by at least two when a building is added, starting at $n \geq 1$? |

## Research practice

I select the problems, direct the investigations and give mathematical guidance. AI agents assist with proof search, code and Lean formalization. The linked submissions track external review separately from the results checked in Lean.
