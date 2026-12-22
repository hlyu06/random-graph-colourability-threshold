# The colourability threshold of a random graph with a growing number of colours

**Hongyi Lyu**<br>
School of Mathematics<br>
Monash University<br>
Clayton VIC 3800<br>
Australia<br>
[hongyi.lyu1@monash.edu](mailto:hongyi.lyu1@monash.edu)

Research draft dated 21 December 2026 · [Read the paper (PDF, 42 pages)](Threshold.pdf)

## Main results

We study the threshold for $q$-colourability in $G(n,m)$ and $G(n,p)$. Coja-Oghlan, Isaev, Kang and Zakharov asked whether the gap between the upper and lower bounds for $G(n,m)$ could be reduced to $o(1)$ in average degree.

**Theorem 1.1** answers this question. Write $d=2m/n$ and put

$$
d_{\ast}(q)=(2q-1)\log q-1,\qquad \eta=\frac{d^2}{n}+\frac{1}{\sqrt{\log d}}.
$$

When $m/n\to\infty$ and $m=o(n^{3/2})$, the gap $2\eta$ tends to zero. With high probability both implications hold simultaneously for all integers $q\ge 3$.

- If $d\le d_{\ast}(q)-\eta$, then $G(n,m)$ is $q$-colourable.
- If $d\ge d_{\ast}(q)+\eta$, then $G(n,m)$ requires more than $q$ colours.

In either model, the failure quantile at a fixed level $0<\gamma<1$ is the least $d$ for which the probability of needing more than $q$ colours is at least $\gamma$. In $G(n,p)$ we use the expected average degree $d=(n-1)p$.

Suppose $q\to\infty$. When $q\log q=o(\sqrt n)$, Theorem 1.1 also gives $d_{\ast}(q)+o(1)$ for every fixed failure quantile in both models.

**Theorem 1.2** gives the following formula for each such quantile in both models whenever $n\ge c q^2$ for some fixed $c>0$.

$$
d_{\ast}(q)+\frac{q^2}{n}\left(2-\log(1+2\log q)-2\log^2 q\right)+o(1).
$$

**Theorem 1.3** locates each fixed failure quantile in both models at $D(n,q)+o(1)$ when $n/q\ge (\log q)^2$. Here $D(n,q)$ is the least average degree in $G(n,m)$ at which the expected number of partitions into $q$ nonempty independent sets is at most $\exp(n/(2q))$. Each partition is counted once, regardless of the order of its classes.

These results do not require $q$ to divide $n$.

**Proposition 8.1** treats a separate limit. For each fixed $\epsilon>0$ and every sufficiently large fixed $q$, let

$$
d_{\epsilon}=d_{\ast}(q)+\frac{(\log q)/3+7/12+\epsilon}{q}.
$$

As $n$ tends to infinity, $G(n,d_{\epsilon}/n)$ requires more than $q$ colours with high probability.

## Suggested citation

Hongyi Lyu. *The colourability threshold of a random graph with a growing number of colours*. Research draft, 21 December 2026.

## Author’s disclosure

I have conducted an internal audit of this paper.

I used AI tools in developing the mathematics and preparing this paper. I take responsibility for the content.

I plan to formalise and verify the mathematical results of this paper in Lean after its initial public release on GitHub.
