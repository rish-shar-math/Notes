12-24-12 22:19
Tags: 
#Note
#AlsoSee [[Divisors on varieties]], [[Intersection Pairing for Curves on Surfaces]]

---
Let $X$ be a smooth connected projective surface (so a variety of dimension 2). We define the intersection number for two prime divisors $Z_{1},Z_{2}$ on $X$.

>[!info] Naive definition of Intersection Number
> $$ Z_{1} \cdot Z_{2} := \sum_{P \in Z_{1}\cap Z_{2}} \mathrm{dim}\mathcal{O}_{X,P}/(f_{1,P},f_{2,P}) $$
where $(f_{1,P}), (f_{2,P})$ are the principal ideals corresponding to $Z_{1}$ and $Z_{2}$ and $Z_{1} \neq Z_{2}$.

Note that $$
\mathrm{dim}\mathcal{O}_{X,P}/(f_{1,P},f_{2,P}) = \mathrm{dim}\mathcal{O}_{Z_{1},P}/(f_{2,P}) = v ^{Z_{1}}_{P}(f_{2,P})
$$
Similarly, 
$$
\mathrm{dim}\mathcal{O}_{X,P}/(f_{1,P},f_{2,P}) = \mathrm{dim}\mathcal{O}_{Z_{2},P}/(f_{1,P}) = v ^{Z_{2}}_{P}(f_{1,P})
$$

But this definition does not let us define an [[Intersection Pairing on Surfaces]] since we haven't defined $Z\cdot Z$.

>[!info] Not so Naive Definition
> Let $Z_{1},Z_{2}$ be prime divisors on $X$ that are not necessarily distinct.
> 1. Choose open subsets $(U_{i})_{i\in I}$ in $X$ with $I = \{ 1,\dots,r \}$ for some $r$. Choose $f_{i} \in \mathcal{O}_{X}(U_{i})$ such that $U_{i}$ cover $Z_{2}$, each $U_{i}$ meets $Z_{2}$ and such that $\mathrm{div}(f_{i}) = Z_{1} \cap U_{i}$ on $U_{i}$. In particular, $I(Z_{1} \cap U_{i}) = (f_{i})$. (Can do this by taking two open covers such that the conditions for $Z_{1}$ and $Z_{2}$ are satisfied separately and then taking a common refinement)
> 2. Since $f_{i}$ and $f_{j}$ generate the same ideal of $\mathcal{O}_{X}(U_{ij})$, there are unique $f_{ij}$ in $\mathcal{O}_{X}(U_{ij})^{\times}$ (see remark below) such that $f_{i} = f_{ij}f_{j}$ in $\mathcal{O}_{X}(U_{ij})$. Note that $f_{ij}f_{jk}=f_{ik}$ on $U_{ijk}$.
> 3. Define $g_{i}:=f_{i1} \in \mathcal{O}_{Z_{2}}(Z_{2}\cap U_{i 1})^{\times}$. Note that $g_{1}=1$ and $g_{i}=f_{ij}g_{j}$ in $\mathcal{O}_{Z_{2}}(Z_{2}\cap U_{ij1})$. This shows that $g_{i} \neq 0$ in $\mathcal{O}_{Z_{2}}(Z_{2}\cap U_{i 1})$. For $P \in Z_{2}$ and $i$ such that $P \in U_{i}$, the number $v_{P}(g_{i})$ is independent of $i$ since $g_{i},g_{j}$ differ by a unit.
> 4. Now define $$ Z_{1}\cdot Z_{2} := \sum_{P \in Z_{2}} v_{P}(g_{i_{P}}) = \sum_{P \in Z_{2}-Z_{2}\cap U_{1}}v_{P}(g_{i_{P}})$$
>    where $i_{P}\in I$ such that $P \in U_{i_{P}}$.

>[!important] Remark:
> Since $\mathcal{O}_{X}(U_{i}) \subset \mathcal{O}_{X}(U_{ij}) \subset \mathcal{O}_{X,P}$, we know that $f_{i}$ generates prime ideals in $\mathcal{O}_{X}(U_{i})$ and $\mathcal{O}_{X,P}$ (due to localisation) and so it must generate a prime ideal in $\mathcal{O}_{X}(U_{ij})$. Therefore $I(Z_{1} \cap U_{ij}) = \sqrt{ (f_{i}|_{U_{ij}}) } = (f_{i}|U_{ij})$. 

>[!note] Proposition 1
>The number $Z_{1}\cdot Z_{2}$ does not depend on the choice of $f_{i}$.

>[!tldr] Proof
 >Assume that we have $f_{i}'$ satisfying the same conditions as the $f_{i}$'s. Then $f_{i}' = u_{i}f_{i}$ with $u_{i} \in \mathcal{O}_{X}(U_{i})^{\times}$, $f_{ij}' = \frac{f_{i}'}{f_{j}'} = (\frac{u_{i}}{u_{j}})f_{ij}$ and $g_{i}' = \frac{u_{i}}{u_{1}}g_{i}$. This gives $$ (Z_{1}\cdot Z_{2})' = Z_{1}\cdot Z_{2} + \sum_{P}v_{P}\left( \frac{u_{i_{P}}}{u_{1}} \right) = Z_{1} \cdot Z_{2} + \mathrm{deg}\left( \mathrm{div}\left( \frac{1}{u_{1}} \right) \right) = Z_{1} \cdot Z_{2}
$$

Last equality holds because [[Degree of Principal Divisor on a Projective Variety]] is 0.

>[!note] Proposition 2
>The integer $Z_{1}\cdot Z_{2}$ does not depend on the choice of $1$ in step 3.

>[!tldr] Proof
>Assume we used $U_{2}$ instead of $U_{1}$. Then $g_{i}' = f_{i2} = f_{i1}f_{12} = g_{i}f_{12}$. Hence $$
> (Z_{1}\cdot Z_{2})' = Z_{1}\cdot Z_{2} + \mathrm{deg}(\mathrm{div}(f_{12})) = Z_{1}\cdot Z_{2}
$$

>[!note] Proposition 3
>The integer $Z_{1} \cdot Z_{2}$ does not depend on the choice of cover $U_{i}$.

>[!tldr] Proof
>Given two covers ${U_{i}}_{i\in I}$ and ${U_{j}'}_{j \in J}$, consider a common refinement given by $\{ U_{i}\cap U_{j}' \}_{i,j}$. Enough to show the proposition for the covers $U_{i}$ and $U_{i}\cap U_{j}'$.
>Let $f_{i},g_{i} = f_{i1}$ be the functions for the first cover and $h_{i,j},g_{i,j}' = h_{i,j,1,1}$ for the second cover.
>Then let $t_{ij} \in \mathcal{O}_{X}(U_{i}\cap U_{j}')^{\times}$ such that $f_{i}t_{ij} = h_{ij}$. Then we know $$g'_{ij}t_{11}f_{1} = g_{ij}'h_{11} = h_{ij} = t_{ij}f_{i}$$
>This gives $g'_{ij}t_{11}f_{1} = t_{ij}f_{1}g_{i}$. Which implies $$(Z_{1}\cdot Z_{2})' = Z_{1}\cdot Z_{2} - \mathrm{deg}(\mathrm{div}(t_{11})) = Z_{1}\cdot Z_{2}$$

This new definition coincides with the naive definition when $Z_{1}\neq Z_{2}$.

>[!note] Proposition 4
>Let $Z_{1}\neq Z_{2}$ prime divisors. Then $Z_{1} \cap Z_{2}$ is finite. For all $P \in Z_{1}\cap Z_{2}$ there is an open affine $U_{P}\subset X$ with $P\in U_{P}$ such that $U_{P}\cap Z_{1}\cap Z_{2} = \{ P \}$ and $f_{1,P}$ and $f_{2,P} \in \mathcal{O}_{X}(U_{P})$ such that $I(Z_{1}\cap U_{P}) = (f_{1,P})$ and $I(Z_{2}\cap U_{P}) = (f_{2,P})$. For such a collection $U_{P}$, $$
>Z_{1}\cdot Z_{2} = \sum _{P \in Z_{1}\cap Z_{2}} \mathrm{dim}\mathcal{O}_{X}(U_{P})/(f_{1,P},f_{2,P})
$$

>[!tldr] Proof
>As $Z_{1}\cap Z_{2}$ is closed in the projective curve $Z_{1}$ and not equal to it, it is finite. We have from proposition 1 of [[Divisors on varieties]], that there is a collection of $U_{i}$'s such that $I(Z_{1}\cap U_{i}) = (f_{i})$ for some $f_{i} \in \mathcal{O}_{X}(U_{i})$. For each $P \in Z_{1}\cap Z_{2}$, pick a $U_{i}$ containing $P$, remove all other intersection points from this set, and choose an affine open subset (containing $P$) of whatever open set remains (can do this since affine opens form a basis for projective varieties). The restriction of the $f_{i}$ to this set will give the required $f_{1,P}$ and $f_{2,P}$. This gives the required collection $(U_{P},f_{1,P},f_{2,P})$. 
>
>Extend this collection to $(U_{i},f_{1,i},f_{2,i})_{i\in I}$ such that $U_{i}\cap Z_{2}\cap Z_{1}$ have at most one element, are disjoint, and such that $U_{i}$ satisfy condition 1 of the Not so Naive Definition above. For $P \in Z_{2}$, let $i_{P}$ be an $i \in I$ such that $U_{i}$ contains $P$; this $i_{P}$ is unique if $P$ is in $Z_{1}\cap Z_{2}$.
>
>Now, $g_{i} = \frac{f_{1,i}}{f_{1,1}}$ and note that $f_{1,i}\in \mathcal{O}_{X}(U_{i})$ is not everywhere zero since $Z_{1} \neq Z_{2}$. So $f_{1,i}$ give rational functions on $Z_{2}$. 
> $$Z_{1}\cdot Z_{2} = \sum_{P \in Z_{2}}v_{P}(f_{1,i_{P}}/f_{1,1}) = \sum_{P\in Z_{2}}v_{P}(f_{1,i_{P}}) - \sum_{P\in Z_{2}}v_{P}(f_{1,1}) = \sum_{P\in Z_{2}} \mathrm{dim}\frac{\mathcal{O}_{Z_{2},P}}{(f_{1,i_{P}})}$$
>Now note that if $U_{i}\cap Z_{1}\cap Z_{2}$ is empty, $\mathcal{O}_{Z_{2}}(Z_{2} \cap U_{i})/(f_{1,i}) = \mathcal{O}_{X}(U_{i})/(f_{1,i},f_{2,i}) = 0$ and $\mathcal{O}_{Z_{2},P} = \mathcal{O}_{X,P} /(f_{2,i_P})$ which gives 
>$$ Z_{1} \cdot Z_{2} = \sum _{P \in Z_{2}}\mathrm{dim} \mathcal{O}_{X,P} / (f_{1,i_{P}},f_{2,i_{P}}) = \sum_{P \in Z_{1}\cap Z_{2}} \mathrm{dim} \mathcal{O}_{X,P} / (f_{1,i_{P}},f_{2,i_{P}})$$ $\square$

This shows that if $Z_{1} \neq Z_{2}$, then $Z_{1} \cdot Z_{2} \ge 0$. But if $Z_{1}=Z_{2}$, then this can be negative.

>[!note] Proposition 5
>Situation as in the last proposition. If $Z_{1} \neq Z_{2}$ and for all $P$ in $Z_{1} \cap Z_{2}$ the tangent spaces $T_{Z_{1}}(P)$ and $T_{Z_{2}}(P)$ have a trivial intersection inside $T_{X}P$ then $Z_{1}\cdot Z_{2} = \#(Z_{1}\cdot Z_{2})$. We say that $Z_{1}$, $Z_{2}$ intersect transversally in this case.



---
# References:
[[Divisors on varieties]]
[[Degree of Principal Divisor on a Projective Variety]]