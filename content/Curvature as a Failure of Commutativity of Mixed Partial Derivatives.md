01-25-06 22:13
Tags: 
#Note 
#AlsoSee : [[Curvature]], [[Curvature as a Failure of Vanishing of The Square of deRham Differential]]

---
Let $\nabla$ be a connection on a vector bundle $E$ over a manifold $M$. Let $\gamma:I_{1}\times I_{2} \to M$ be a smooth map and $u : I_{1} \times I_{2} \to E$ be map above it.
Then 
>[!note] Proposition
> $$ \frac{\nabla^{2}u}{ds dt} - \frac{\nabla^{2}u}{dt ds} = k_{\nabla}\left( \frac{d \gamma}{ds}, \frac{d \gamma}{dt} \right) (u) $$

>[!tldr] Proof
>Note from [[Pullbacks of Curvatures]], we have $$k_{ \gamma^{*}\nabla}\left(\frac{d}{ds}, \frac{d}{dt} \right) = k_{\nabla}\left(\frac{d\gamma}{ds}, \frac{d \gamma}{dt} \right)$$
>So the RHS becomes $$\nabla^{\gamma}_{\frac{d}{ds}}\left( \nabla^{\gamma}_{\frac{d}{dt}}(u) \right) - \nabla^{\gamma}_{\frac{d}{dt}}\left( \nabla^{\gamma}_{\frac{d}{ds}}(u) \right) - \nabla^{\gamma}_{\left[ \frac{d}{ds}, \frac{d}{dt} \right]}(u)= \frac{\nabla^{2}u}{dsdt} - \frac{\nabla^{2}u}{dtds}$$
>But $\left[ \frac{d}{ds}, \frac{d}{dt} \right] = 0$. Since partial derivatives commute on $I_{1}\times I_{2}$.

# Consequence:
We can use this result to show the following 
>[!note] Proposition
> For a flat connection $\nabla$, the parallel transport depends only on the homotopy class of the path.

>[!tldr] Proof
> TODO
> 

as a corollary we get 

>[!note] Corollary
> If $M$ is simply connected, then a vector bundle $E \to M$ is trivialisable iff it admits a flat connection.
> 


---
# References:
[[Curvature]]
[[Parallel Transport]]