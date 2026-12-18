01-25-07 10:15
Tags: 
#Note 
#AlsoSee : [[Connections]], [[Curvature]]

---
We saw in [[Transition Maps for Local Connection and Curvature Matrices]], that $k' = g^{-1}kg$ where $k'$ and $k$ are local curvature matrices over open subsets $U',U \subset M$ for a given vector bundle $E$ with connection $\nabla$ and $g$ is the transition matrix for the local frames $e',e$ over $U',U$.
This suggests that the simplest invariant for the connection that does not depend on the frame must be $\mathrm{Tr}(k) = \mathrm{Tr}(k')$. 
This lets us define the trace of the curvature as a global 2-form by gluing together these local 2-forms since they agree on the intersections as shown above.
Thus we get a 2-form $$
\mathrm{Tr}(k_{\nabla}) \in \Omega^{2}(M)
$$
with the property that for any local frame $e$ over an open set $U$, $$
\mathrm{Tr}(k_{\nabla})|_{U} = \mathrm{Tr}(k) \in \Omega^{2}(U)
$$
where $k$ is the local connection matrix again.

We can also look at it as a map $$
\mathrm{Tr} : \Omega^{2}(M,\mathrm{End}(E)) \to \Omega^{2}(M)
$$
by applying the trace at each point to the curvature. Since $\mathrm{Tr}: \mathrm{End} E \to \mathbb{R}$ (or $\mathbb{C}$) makes sense as a map, so we are essentially doing the trace operation fiberwise.
$$
\mathrm{Tr}(k_{\nabla}) := \Lambda^{2}\Gamma(TM) \xrightarrow{k_{\nabla}} \Gamma(\mathrm{End}E) \xrightarrow{\mathrm{Tr}} C^{\infty}(M)
$$

# Some Properties
For any vector bundle $E$ over $M$, 
1. $\mathrm{Tr}(k_{\nabla})$ is a closed differential form, whose cohomology class depends only on the vector bundle $E$ and not on the connection $E$. (!!!)
2. In the real case, this class is just zero.
3. In the complex case, $$
c_{1}(E) := \left[ \frac{1}{2\pi i}\mathrm{Tr}(k_{\nabla}) \right] \in H^{2}(M, \mathbb{C})
$$
	is an integral cohomology class. This is the **First Chern Class** of $E$.
4. For any two vector bundles $E,E'$, one has $$
c_{1}(\bar{E}) = - c_{1}(E)
$$$$
c_{1}(E \oplus E') = c_{1}(E) + c_{1}(E')
$$
$$
c_{1}(E\otimes E') = \mathrm{rk}(E) c_{1}(E') + \mathrm{rk}(E')c_{1}(E)
$$

---
# References:
[[Transition Maps for Local Connection and Curvature Matrices]]
