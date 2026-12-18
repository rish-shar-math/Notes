12-24-22 18:23
Tags: 
#Note 
#AlsoSee [[Existence of a Line on a Cubic Surface]], [[27 Lines on a Cubic Surface]]

---
Let $X = Z_{\mathrm{proj}}(f)\subset \mathbb{P}^{3}$ is a cubic surface and $H \subset \mathbb{P}^{3}$ is a plane. Then $X \cap H \subset H \cong \mathbb{P}^{2}$ is a closed subset defined by a homogeneous polynomial of degree 3. So it may be one of the following forms: 
1. A cubic (may not be smooth but is still irreducible)
2. Union of a smooth conic and a line
3. Union of 3 distinct lines, which may or may not intersect at a common point.

>[!tldr] Proof
> WLOG, we can make a projective transformation which brings $H = Z_{\mathrm{proj}}(x_{3})$. Then $f$ cuts out $X \cap H$ by a cubic polynomial $f(x_{0},x_{1},x_{2},0)$. We need to show that this cut out is not a union of two lines or a single line with repetition. 
> Suppose FTSOC, that it is. Then let $L$ be one of those repeated lines. Make another projective transform that sends $L$ to $Z(x_{2},x_{3})$ while keeping $H$ fixed.
> Then $f(x_{0},x_{1},x_{2},x_{3}) = x_{3}g(x_{0},x_{1},x_{2},x_{3}) + x_{2}^{2}h(x_{0},x_{1},x_{2},x_{3})$. This is because once we put $x_{3}=0$, we are left with a cubic in $x_{0},x_{1},x_{2}$ with $x_{2}$ as a double factor since $L$ is a repeated line. But then any point $(\lambda : \mu : 0 : 0)$ on which $g$ vanishes is a singular point of $X$.

---
# References:
