# Almost sure escape under decreasing conductances on a recurrent graph of degree three

**Zhouding Liu** · Research preprint · 5 pages

[Read the paper](Decreasing_Networks.pdf) · [LaTeX source](Decreasing_Networks.tex) · [Li and Park, Remark 6.5 and end of Section 7](https://arxiv.org/html/2609.28848v2#S6)

## The questions

[Li and Park](https://arxiv.org/abs/2609.28848v2) disproved the decreasing recurrence conjecture of [Amir, Benjamini, Gurel-Gurevich and Kozma](https://arxiv.org/abs/1504.04870). Their construction gives escape with probability at least $1-\delta$ for any prescribed $\delta>0$. They ask whether an example exists with bounded degree or bounded total vertex conductance, and whether almost sure transience is possible.

## Result

Theorem 1.1 gives a single example with all these properties.

- The fixed graph is simple, connected and recurrent. Its maximum degree is **three**, which is optimal.
- Every edge initially has weight one. For any fixed $0<\alpha<1/2$, each change lowers one previously unchanged edge to $\alpha$. The deterministic gaps between successive changes can exceed any prescribed sequence.
- Every frozen network, including the limit, is recurrent. From every starting point the changing walk **almost surely leaves every finite set forever**.
- The same construction works in discrete time, in continuous time with edge rates equal to conductances, and with a rate-one clock.

The proof uses the moving boundary and record strategy of Li and Park. A uniform Poisson estimate on finite graphs controls both the exit distribution and the probability of crossing too early, including unfinished excursions. No optimality is claimed for the threshold $1/2$. This paper concerns the recurrent initial network question. Question 7.4 of Li and Park concerns a transient limit.

This is an AI-assisted, unrefereed proof. Independent checks of the corridor crossing bound and the summable record estimates are welcome.

Build with `latexmk -pdf Decreasing_Networks.tex` using TeX Live.

**Keywords** — random walks in changing environments, recurrence, transience, Rayleigh monotonicity, decreasing conductances, time-inhomogeneous Markov chains, uniformly elliptic networks, bounded degree.
