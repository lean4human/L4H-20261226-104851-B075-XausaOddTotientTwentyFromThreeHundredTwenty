# Is the nested totient on odd numbers always twenty from the three hundred and twentieth term onward

## Original statement

Is the nested totient on the first $n$ positive odd numbers equal to $20$ for every integer $n\ge320$?

## Source or original work

Paolo Xausa proposed the conjecture in OEIS A380415 in January 2025. Luis Palacios Vela and Christian Wolird had observed apparent boundedness for odd inputs. In Open Math Agents, mradon1337 stated the conjectures and Cryptokraken974 gave two reductions. Finite checks are due to sashaMSU, gabriellignelli and longvvy. Building on work by Cryptokraken974, vincentkoc verified a bounded range of inputs to the outer layers.

## Definitions and assumptions

Let $\varphi(m)$ count the integers from $1$ through $m$ coprime to $m$. For each integer $n\ge 1$, start at $t_{n+1}=0$. For $k=n,n-1,\ldots,1$ in that order set

$$t_k=\varphi(2k-1+t_{k+1}),\qquad a(n)=t_1.$$

Thus the innermost totient is taken at $2n-1$, and the outermost odd summand is $1$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Paolo Xausa on nesting Euler’s totient function along the odd numbers

https://raw.githubusercontent.com/oeis/oeisdata/539e9c691cf8155b3c1aee211f57bd15f6acab75/seq/A380/A380415.seq

Paper 6b2f933b261a73f3bc59f423 / 3 / root

SHA-256: 7d1ab4e471774f88e14432ebb0e7793c514f4ad620f29afcba762b063fa34577

Paolo Xausa, OEIS A380415, revision sixteen, lines five through eight, Conjecture two on the exact cutoff.

%N A380415 a(n) = phi(1 + phi(3 + phi(5 + ... + phi(2*n-1)))), where phi is Euler's totient function (A000010).
%C A380415 Inspired by A380340, A380341 and A380342.
%C A380415 Conjecture 1: a(n) can be only 1, 2, 6, 12, 18, 20, 22, 36, 42, 48, 72, 96 or 108.
%C A380415 Conjecture 2: for n >= 320, a(n) = 20.
