# Almost sure escape under decreasing conductances on a recurrent graph of degree three

**Zhouding Liu** · Research preprint · 5 pages · Version 2

[Read the revised paper](Decreasing_Networks_v2.pdf) · [LaTeX source](Decreasing_Networks_v2.tex) · [Li and Park, Remark 6.5 and end of Section 7](https://arxiv.org/html/2609.28848v2#S6)

## The questions

[Li and Park](https://arxiv.org/abs/2609.28848v2) disproved the decreasing recurrence conjecture of [Amir, Benjamini, Gurel-Gurevich and Kozma](https://arxiv.org/abs/1504.04870). Their construction gives escape with probability at least $1-\delta$ for any prescribed $\delta>0$. They ask whether an example exists with bounded degree or bounded total vertex conductance, and whether almost sure transience is possible.

## Theorem 1.1

The graph is connected, simple and recurrent. Its maximum degree is **three**, which is optimal. Every edge starts at one. Each change decreases a single previously unchanged edge. All frozen networks, including the limit, are recurrent.

**Changing only the times of the same ordered changes can switch the walk from recurrence to almost sure transience.** The same schedules work from every starting vertex in discrete time, in continuous time with edge rates equal to conductances, and with a rate-one clock.

- Every fixed $0<\alpha<1$ is allowed, including values arbitrarily close to one. Each changed edge can be lowered to exactly $\alpha$.
- Alternatively, all values can stay in $[\alpha,1]$ with successive decreases tending to zero, so the networks converge uniformly.
- Lower bounds on all gaps between changes can be prescribed before the graph is built.

## Versions and companion paper

The [first version](Decreasing_Networks.pdf) ([source](Decreasing_Networks.tex)) gives a direct one-dimensional argument for $\alpha<1/2$. The revised proof uses a second coordinate and a truncated Cauchy kernel. A different connection between the strips in [Recurrence on a transient graph](https://github.com/ffxrqyzby954-create/Recurrence-on-a-Transient-Graph) answers Li and Park's Question 7.4. Both revised arguments are self-contained.

This is an AI-assisted, unrefereed proof. Independent checks of the entrance, overshoot and timing estimates are welcome.

Build with `latexmk -pdf Decreasing_Networks_v2.tex` using TeX Live.

**Keywords** — random walk in changing environments, recurrence, transience, Rayleigh monotonicity, decreasing conductances, uniform convergence, bounded degree, Cauchy kernel.
