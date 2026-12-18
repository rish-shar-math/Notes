12-24-22 11:25
Tags: 
#Note 
#AlsoSee : [[27 Lines on a Cubic Surface]]

---
>[!note] Proposition 1
>Suppose there is a cubic surface containing only finitely many lines. Then every cubic surface contains a line.

>[!tldr] Proof
> We work with the moduli space of cubic surfaces containing a line. 
> 
> A homogeneous polynomial of degree 3 in 4 variables has $\binom{3+3}{3} = 20$ coefficients. But polynomials which are scalar multiples of each other define the same variety. So the parameter space of cubic surfaces $X = Z_{\mathrm{proj}(f)} \subset \mathbb{P}^{3}$ is $\mathbb{P}^{19}$.
> 
> Lines in $\mathbb{P}^{3}$ are parametrised by planes in $\mathbb{P}^{4}$ passing through the origin. This is precisely $\mathrm{Gr}(2,4)$. This is 4 dimensional.
> 
> So we get $\sum \subset \{ (X,L) \in \mathbb{P}^{19}\times \mathrm{Gr}(2,4) \mid L \subset X\} \subset \mathbb{P}^{19}\times \mathrm{Gr(2,4)}$. 
> Let $[f] \in \mathbb{P}^{19}$ and $L \in U_{12}\subset\mathrm{Gr}(2,4)$. Then $L$ is defined by the span of $(1,0,a,c)$ and $(0,1,b,d)$ where $(a,b,c,d) \in \mathbb{A}^{4}$. $L$ lies on $X = Z_{\mathrm{proj}}(f)$ iff $$ f(\lambda, \mu, a\lambda + b\mu, c \lambda + d \mu) = 0 \ \forall \ \lambda,\mu \in k $$
> This is a cubic in $\lambda,\mu$ and hence gives 4 polynomial equations in the coefficients of $f$ and $a,b,c,d$. Therefore, $\sum$ is a closed subset with each irreducible component having dimension $\ge 19$.
>  
> Consider the morphism $\pi : \sum \subset \mathbb{P}^{19} \times \mathrm{Gr}(2,4) \to \mathbb{P}^{19}$ defined by inclusion followed by projection. Since closed subsets and products of projective varieties are projective, we get that $\sum$ is projective (See ref 2,3). So $\pi$ is a morphism of projective varities and hence closed (see ref 1). 
> Now if $\mathrm{dim}\pi\left( \sum_{i} \right) < 19$ for all $i$, then each fiber of $\pi$ is of positive dimension and hence every cubic surface has infinitely many lines, contradictory to our assumption. Therefore, for some $i$, $\mathrm{dim}\pi\left( \sum_{i} \right) = 19$. So $\pi$ is surjective and we are done. 
> 

>[!note] Proposition 2
>Every cubic surface contains a line.

>[!tldr] Proof 
> Take the fermat cubic surface, $$ x_{0}^{3} + x_{1}^{3} + x_{2}^{3} + x_{3}^{3} = 0$$
> 
> This has only finitely many lines (see [[Fermat Cubic]]), hence by Prop 1, we are done.


---
# References:
1. [[Morphisms of Projective Varities are Closed]]
2. [[Closed Subsets of Projective Varieties are Projective]]
3. [[Products of Projective Varieties are Projective]]
4. [[Fermat Cubic]]