01-25-06 22:46
Tags: 
#Note 
#AlsoSee : [[Curvature]], [[Pullbacks of Connections]]

---
Note that we can treat curvature locally with respect to a local frame and specify it completely by its matrix. This satisfies the relation $$
k_{\nabla } = \omega \wedge \omega + d\omega
$$
where $\omega$ is the connection matrix with the same local frame.

Then it is a natural consequence that we can treat pullbacks of curvatures locally via these matrices. 

Let $\phi : N \to M$ be a smooth map of manifolds and $E$ a vector bundle over $M$, with $\nabla$ a connection on $E$.

Then $k_{ \phi^{*}\nabla} = \phi^{*}k_\nabla$. This is just using the local formula for $k_{\nabla}$ as above in terms of $\omega$.
$$
k_{ \phi^{*}\nabla} = (\phi^{*}\omega)\wedge( \phi^{*}\omega) + d( \phi^{*}\omega)
$$$$
= \phi^{*}(\omega \wedge \omega + d\omega) = \phi^{*}k_{\nabla}
$$
as desired.
We are using the fact that $\phi^{*}$ commutes with wedges and $d$.

This implies that 
>[!note] Proposition 
>$$k_{ \phi^{*}\nabla}(X,Y) = k_{\nabla}((d\phi)(X),(d\phi)(Y))$$


---
# References:
[[Curvature]]