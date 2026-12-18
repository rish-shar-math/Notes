01-25-06 17:55
Tags: 
#Note 
#AlsoSee : [[Derivatives of Paths in Vector Bundles]]

---
>[!info] 
Let $u : I \to E$ be a path in a vector bundle $E$ over $M$.
Then $u$ is called **parallel** if $$
\frac{\nabla u}{dt} = 0
$$

>[!note] Proposition
>Given a path $\gamma:I \to M$, $t_{0} \in I$, for all $u_{0} \in E_{\gamma(t_{0})}$, there exists a unique $u : I \to E$ above $\gamma$ that is parallel and such that $u(t_{0}) = u_{0}$.

>[!tldr] Proof
> Look locally. We want $u(t) = \sum u_{i}(t)e_{i}(\gamma(t))$ where $e_{i}$ form a local frame on an open set $U$ of $M$. We want to find $u_{i}$ such that $u$ is parallel.
> This is equivalent to $$\frac{du_{i}}{dt}(t) + u_{j}(t)\omega^{i}_{j}\left( \frac{d\gamma}{dt}(t) \right) = 0$$
> for all $i$.
> This results in the linear system of ODEs $$\frac{du}{dt} = -(\omega^{i}_{j}\circ \gamma)_{i,j}\cdot u$$
> This can be solved because linear systems are always uniquely solvable and we get $$u(t) = u(t_{0})e^{\int ^{t}_{t_{0}}A(s)ds}$$
> where $A = (\omega^{i}_{j}\circ \gamma)_{i,j}$.
> Note that this defines $u$ on the preimage of $U$ along $\gamma$. To define it on the whole of $I$, we need to piece together what we get by considering an open cover of $M$ with local trivialisations. But this is fine since our $u$ is unique locally, the different local values must agree and so we can obtain a unique global $u$.

---
## Parallel Transport 

This allows to define the parallel transport.
>[!info] 
>Given any path $\gamma:I \to M$, and $t_{0},t_{1}\in I$, we can define the parallel transport along $\gamma$ (w.r.t. $\nabla$) from time $t_{0}$ to $t_{1}$ as the map $$T_{\gamma}^{t_{0},t_{1}} : E_{\gamma(t_{0})} \to E_{\gamma(t_{1})}$$
>which takes a $u_{0}$ and sends it to $u(t_{1})$ where $u : I \to E$  is the unique path above $\gamma$ that is parallel and such that $u(t_{0}) = u_{0}$.

>[!note] Proposition 1
> 1. Each $T_{\gamma}^{t_{0},t_{1}}$ is a linear isomorphism
> 2. $T_{\gamma}^{t_{0},t_{1}}\circ T_\gamma^{t_{1},t_{2}} = T_{\gamma}^{t_{0},t_{2}}$ for all $t_{0},t_{1},t_{2} \in I$

>[!tldr] Proof
> First note that for $u,v \in E_{\gamma(t_{0})}$, we have parallel paths $\tilde{u}, \tilde{v} : I \to E$ above $\gamma$ with $\tilde{u}(t_{0}) = u$ and $\tilde{v}(t_{0})=v$. Then we have $\tilde{u} + \tilde{v} : I \to E$ is a parallel path above $\gamma$ with $(\tilde{u}+\tilde{v})(t_{0}) = u+v$. Therefore, $$T_{\gamma}^{t_{0},t_{1}}(u+v) = (\tilde{u} + \tilde{v})(t_{1}) = T_{\gamma}^{t_{0},t_{1}}(u) + T_{\gamma}^{t_{0},t_{1}}(v)$$
> which means that the map is linear.
> 
> It is an isomorphism since it is an injective map (parallel path above $\gamma$ passing through $0 \in E_{\gamma(t_{0})}$ is just $\gamma$ itself) between vector spaces of the same dimension. This can also be seen by the fact that the solution of a linear ODE vanishing at a point must vanish everywhere.
> 
> The second one is trivial.

## Parallel Transports determine the connection
Consider a point $x_{0} \in M$ and another point $p_{0}\in E_{x_{0}}$. Then we can consider all paths through $x_{0}$ in $M$, and take parallel transports along those paths and transport $p_{0}$ above any $x \in M$. Therefore we get a section $s$ of $E$ such that $d_{\nabla}(s) = 0$. We can use this to find local frames of $M$, such that $d_{\nabla}$ vanishes on these. This gives a local description of $\nabla$ purely using the Parallel Transports. 

---
# References:
[[Derivatives of Paths in Vector Bundles]]
[[Solving a First Order ODE]]
[[ODE]]