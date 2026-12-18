01-25-10 14:50
Tags: 
#Note 
#AlsoSee : [[Homotopy Groups of Spheres]], 

---
Assume for now that all manifolds are embedded in some euclidean space. (Whitney's Embedding Theorem says that we can always do this).

>[!note] Theorem
> Let $f : M \to N$ be continuous map between smooth manifolds with $N$ compact.
> Then there exists a smooth map $g : M\to N$ that is homotopic to $f$.
> For a basepoint $x_{0}\in M$, we can ensure that $g(x_{0}) = f(x_{0})$ and that the homotopy is base point preserving, i.e. $$
H(x_{0},t) = f(x_{0}) = g(x_{0}) \quad \forall t
$$

>[!tldr] Proof 
> 1. For a map $f : M \to \mathbb{R}$, there exists a smooth $g$ with $|f-g| \le \varepsilon$ and $g(x_{0}) = f(x_{0})$.
>    Proving this immediately implies there exists a smooth approximation for any continuous $f : M \to \mathbb{R}^{\ell}$.
> 2. ([[Tubular Neighbourhood Theorem]]) For $N \subset \mathbb{R}^{\ell}$ smooth and compact, denote $N_{\varepsilon} = \{ x \in \mathbb{R}^{\ell} \mid d(x,N) \le \varepsilon\}$. For $\varepsilon$ small enough, $\exists$ a smooth map $\pi_{\varepsilon} : N_{\varepsilon} \to N$ s.t. $\pi_{\varepsilon}(y) = y$ for all $y \in N$.
> These two are enough to prove the theorem. Take  $\varepsilon > 0$ small enough for $(2)$. Use $(1)$ to find $\tilde{g}: M\to \mathbb{R}^{\ell}$ s.t. $\lvert f(x) - \tilde{g}(x)\rvert < \varepsilon$ for all $x \in M$.  and $(tf + (1-t)\tilde{g})(x) \in N_{\varepsilon}$ for all $x \in M$ and $t \in [0,1]$. Therefore $g = \pi_{\varepsilon}\circ \tilde{ g}$ works with the homotopy between $f,g$ being $$H : M \times I \to N$$
> $$H(x,t) := \pi_{\varepsilon}(tf(x) + (1-t)\tilde{g}(x))$$
> Therefore $g\simeq f$ and $g(x_{0}) = \pi_{\varepsilon}(\tilde{g}(x_{0})) = \pi_{\varepsilon}(y_{0}) = y_{0}$, and $H(x_{0},t) = y_{0}$ for all $t$

---
# References:
[[Tubular Neighbourhood Theorem]]
