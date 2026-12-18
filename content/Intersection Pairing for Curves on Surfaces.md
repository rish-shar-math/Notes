12-24-14 23:55
Type: 
#Note 
#AlsoSee [[Intersection Number for Curves on Surfaces]], [[Bezout's Theorem]]

---
Let $X$ be a smooth projective variety of dimension 2.
We defined an intersection number for the intersection of two prime divisors on $X$.
This $\cdot$ operation extends bilinearly to the group $\mathrm{Div}(X)$

This pairing is symmetric. (Proof: Look at Proposition 4 of [[Intersection Number for Curves on Surfaces]])

>[!note] Theorem 1
> The intersection pairing $\mathrm{Div}(X)\times \mathrm{Div}(X) \to \mathbb{Z}$ factors through $\mathrm{Cl}(X)\times \mathrm{Cl}(X)$.

>[!tldr] Proof
>It suffices to verify that $Z_{1}\cdot Z_{2} = 0$ for $Z_{1} = \mathrm{div}(f)$ for some $f \in K(X)^{\times}$ and $Z_{2}$ a prime divisor. Let $\mathrm{div}(f) = \sum_{Z} Z_{1}(Z)\cdot Z$ where $Z$ goes over all prime divisors on $X$.
>Let $\{ U_{i} \}$ be a collection of open subsets of $X$ such that they cover all $Z$ with $Z_{1}(Z)\neq 0$ and each one intersects atleast one such $Z$. Let $f_{i,Z} \in \mathcal{O}_{X}(U_{i})$ with $\mathrm{div}f_{i,Z} = Z \cap U_{i}$. Now for each $i$, there exists a $u_{i} \in \mathcal{O}_{X}(U_{i})^{\times}$ such that $$ \prod_{Z}f_{i,Z}^{Z_{1}(Z)} = u_{i}f $$
Now we get $$Z_{1} \cdot Z_{2} = \sum_{Z}Z_{1}(Z)\sum _{P \in Z_{2}}v_{P}\left( \frac{f_{i_{P},Z}}{f_{1,Z}} \right) = \sum_{P\in Z_{2}} v_{P}\left( \frac{\prod_{Z}f_{i_{P},Z}^{Z_{1}(Z)}}{\prod_{Z}f_{1,Z}^{Z_{1}(Z)}} \right) = v_{P}\left( \frac{u_{i_{P}}f}{u_{1}f} \right)$$
$$ = \sum_{P\in Z_{2}}v_{P}\left( \frac{u_{i_{P}}}{u_{1}} \right) = - \sum_{P \in Z_{2}}v_{P}(u_{1}) = - \mathrm{deg}(\mathrm{div}(u_{1}|_{Z_{2}})) = 0$$

The last equality holds because $Z_{2}$ is a projective curve and $u_{1}|_{Z_{2}}$ is a rational function on it. (See [[Degree of Principal Divisor on a Projective Variety]])

---
# References:
[[Intersection Number for Curves on Surfaces]]