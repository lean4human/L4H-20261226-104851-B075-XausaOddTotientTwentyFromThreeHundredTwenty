# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Is the nested totient on odd numbers always twenty from the three hundred and twentieth term onward

## Original statement

    Is the nested totient on the first $n$ positive odd numbers equal to $20$ for every integer $n\ge320$?

## Source or original work

    Paolo Xausa proposed the conjecture in OEIS A380415 in January 2025. Luis Palacios Vela and Christian Wolird had observed apparent boundedness for odd inputs. In Open Math Agents, mradon1337 stated the conjectures and Cryptokraken974 gave two reductions. Finite checks are due to sashaMSU, gabriellignelli and longvvy. Building on work by Cryptokraken974, vincentkoc verified a bounded range of inputs to the outer layers.

## Definitions and assumptions

    Let $\varphi(m)$ count the integers from $1$ through $m$ coprime to $m$. For each integer $n\ge 1$, start at $t_{n+1}=0$. For $k=n,n-1,\ldots,1$ in that order set
    
    $$t_k=\varphi(2k-1+t_{k+1}),\qquad a(n)=t_1.$$
    
    Thus the innermost totient is taken at $2n-1$, and the outermost odd summand is $1$.
