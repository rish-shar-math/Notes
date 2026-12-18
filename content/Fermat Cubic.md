12-24-22 12:03
Tags: [[Existence of a Line on a Cubic Surface]]

---
The ***Fermat Cubic*** is defined as the subset of $\mathbb{P}^{3}$ cut out by the polynomial: $$
x_{0}^{3}+x_{1}^{3}+x_{2}^{3}+x_{3}^{3} = 0
$$
This is easily seen to be smooth since we can look at each affine chart of $\mathbb{P}^{3}$, for instance, $U_{3}$. In this case we get the equation $Y_{0}^{3}+Y_{1}^{3}+Y_{2}^{3}+1 = 0$, the Jacobian is given by $$
\begin{pmatrix}
3Y_{0}^{2} & 3Y_{1}^{2} & 3Y_{2}^{2}
\end{pmatrix} 
$$
At any point on the curve this cannot be all zeroes, hence this is smooth. 

>[!note] Proposition 1
>There are exactly 27 lines on the Fermat Cubic.

>[!tldr] Proof
Note that any line $L \subset \mathbb{P}^{3}$ is upto permuting coordinates, equal to $$Z_{\mathrm{proj}}(x_{0}-(a_{2}x_{2}+a_{3}x_{3}),x_{1}-(b_{2}x_{2}+b_{3}x_{3})) $$
This is because the line is an intersection of two planes, but we can pick any two distinct planes from the pencil of planes spanned by those two and get two planes in the above form.
Now $L\subset X$ iff 
$$(a_{2}x_{2}+a_{3}x_{3})^{3} + (b_{2}x_{2}+b_{3}x_{3})^{3}+x_{2}^{3}+x_{3}^{3} = 0$$
This gives us 4 polynomials in $a_{2},a_{3},b_{2},b_{3}$. Obviously if $L \subset X$ then not all of these 4 can be zero.
These polynomials are given by $$a_{2}^{3}+b_{2}^{3}+1, a_{3}^{3}+b_{3}^{3}+1, a_{2}a_{3}^{2}+b_{2}b_{3}^{2}, a_{3}a_{2}^{2}+b_{3}b_{2}^{2}$$
Solving these polynomials in the case of $a_{2} = 0$, we get that $a_{3}^{3} = -1$, $b_{3}=0$ and $b_{2}^{3}=-1$. This gives $Z(x_{0} + \zeta^{i}x_{3}, x_{1} + \zeta^{j}x_{2})\subset X$ for all $0\le i,j \le 2$, where $\zeta$ is a third root of unity. 
If $a_{2}\neq 0$, then we get $a_{3} = 0$, $b_{2}=0$ and $b_{3}^{3}=a_{2}^{3}=-1$. This gives 2 families of 9 lines each on $X$. But since the equation for $L$ was written upto permutation, we get total three families, $$(x_{0}+\zeta^{i}x_{2},x_{1}+\zeta^{i}x_{3}); (x_{0}+\zeta^{i}x_{1},x_{2}+\zeta^{i}x_{3}); (x_{0}+\zeta^{i}x_{3},x_{1}+\zeta^{i}x_{2})$$
which gives exactly 27 lines on $X$.


---
# References:
