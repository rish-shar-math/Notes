11-26-03 10:25
Tags: #Note 

---
# Category of Manifolds
__Mfd__ := Category of manifolds and smooth maps
One can observe: 
- Mfd does not have pullbacks in general
- Or, if it does, the pullback does not preserve the core geometric information. For example, Take the pullback of $\mathbb{R} \to \mathbb{R} ^{2}$ taking $x \mapsto (x,x ^{2})$ with $\mathbb{R} \to \mathbb{R}^{2}$ taking $x \mapsto (x,0)$. The pullback is a point but it doesn't preserve tangential information.
- Transverse points ($\pitchfork$) are well behaved.
- Mfd is idempotent complete.

# Category of (discrete) Manifolds
We define this category as the category characterised by $\mathrm{Mfd} \xhookrightarrow{i} \mathrm{DMfd}_{0}$, where
- $i$ is fully faithful
- $\mathrm{DMfd}_{0}$ has all finite limits (and is idemp. complete)
- $i$ is $\pitchfork$ (i.e. $i$ preserves transverse points and takes them to points.) It takes $\mathbb{R}^{0}$ to the terminal object.
and is universal as such.

We want to find such a category.
## Universal property of $\mathrm{Alg^{fp}}$
For all categories $C$ with finite limits, 

$$
\mathrm{Fun ^{lex}}(\mathrm{Alg_{C^{\infty}}^{fp}}(\mathrm{Set})^{op}, C) \xrightarrow{\simeq} \mathrm{Fun^{ex}}(C ^{\infty},C) = \mathrm{Alg}_{C ^{\infty}}(C)
$$

Then
>[!note] Theorem
> $$\mathrm{Mfd} \hookrightarrow \mathrm{Alg_{C^{\infty}}^{fp}}(\mathrm{Set})^{op}$$
satisfies the universal property for the definition of $\mathrm{DMfd}_{0}$.

So $\mathrm{DMfd}_{0}$ can be defined to be $\mathrm{Alg_{C^{\infty}}^{fp}}(\mathrm{Set})^{op}$.



---
# References:
https://arxiv.org/pdf/1905.06195 | On the Universal property of Derived Manifolds


