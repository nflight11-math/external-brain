---
title: Modular Forms and Hecke Operators
date: 2026-12-07
tags:
  - theory
  - algebra
  - modular-forms
---

## Congruence Subgroups and Characters

$N\ge1$라 하고 $\mathfrak H=\{z\in\mathbb C:\operatorname{Im}z>0\}$라 쓴다.

> [!abstract] Definition (Congruence subgroups)
> $\Gamma_0(N)$은 $\operatorname{SL}_2(\mathbb Z)$ 중 $c\equiv0\pmod N$인 matrices $\left(\begin{smallmatrix}a&b\\c&d\end{smallmatrix}\right)$의 subgroup이다. $\Gamma_1(N)$에는 추가로 $a\equiv d\equiv1\pmod N$을 요구한다.

> [!abstract] Definition (Dirichlet character)
> Modulus $N$의 Dirichlet character는 group homomorphism $\varepsilon:(\mathbb Z/N\mathbb Z)^\times\to\mathbb C^\times$이다. 정수에 값을 쓸 때는 $\gcd(n,N)>1$이면 $\varepsilon(n)=0$으로 연장한다. Unit group 위의 값들은 roots of unity이다.

## Cusp Forms

Cusps는 $\mathbb P^1(\mathbb Q)=\mathbb Q\cup\{\infty\}$의 points이며, level에 관한 cusp classes는 해당 congruence subgroup의 orbits이다. $\gamma=\left(\begin{smallmatrix}a&b\\c&d\end{smallmatrix}\right)\in\operatorname{SL}_2(\mathbb Z)$에 대해 $(f|_2\gamma)(z)=(cz+d)^{-2}f((az+b)/(cz+d))$로 쓴다.

> [!abstract] Definition (Weight 2 cusp form with nebentypus)
> $f:\mathfrak H\to\mathbb C$가 holomorphic이고 다음 두 조건을 만족하면 $f\in S_2(\Gamma_0(N),\varepsilon)$라 쓴다.
>
> 1. 모든 $\gamma\in\Gamma_0(N)$에 대해 $f|_2\gamma=\varepsilon(d)f$이다.
> 2. 모든 $\gamma\in\operatorname{SL}_2(\mathbb Z)$에 대해 $f|_2\gamma$는 해당 cusp에서 holomorphic이고 constant Fourier coefficient가 $0$이다.
>
> 두 번째 조건은 다음과 같이 읽을 수 있다. 적절한 양의 정수 $h$를 택하면 $f|_2\gamma$가 period $h$를 가지며, $v=e^{2\pi iz/h}$에 관한 expansion에 negative powers가 없고 constant term도 $0$이다. 동치로 $\operatorname{Im}z\to\infty$일 때 $f|_2\gamma$는 $0$으로 간다.

Character $\varepsilon$를 **nebentypus**라 부른다. $\infty$에서는 period $1$을 사용할 수 있으므로 $u=e^{2\pi iz}$에 대해 $f(z)=\sum_{n\ge1}a_n(f)u^n$이다. Prime을 $q$로 표시하는 문서에서는 Fourier variable과 혼동하지 않도록 $u$를 사용한다.

## Hecke Operators

> [!abstract] Definition (Normalization of Hecke operators)
> Prime $q\nmid N$에서 $T_q$는 $a_n(T_qf)=a_{qn}(f)+\varepsilon(q)q\,a_{n/q}(f)$로 주어진다. $q\nmid n$이면 $a_{n/q}(f)=0$이다. Prime $q\mid N$에서는 $U_q$를 $a_n(U_qf)=a_{qn}(f)$로 정의한다.

이 formulas가 cusp-form space의 endomorphisms를 정의하고 operators가 서로 commute한다는 사실은 표준 Hecke theory의 정리로 사용한다. Composite-index operators는 coprime indices에서의 곱셈과 $T_{q^{r+1}}=T_qT_{q^r}-\varepsilon(q)qT_{q^{r-1}}$로 정할 수 있다. 여기서 $q\mid N$이면 $T_q=U_q$ 및 $\varepsilon(q)=0$으로 읽는다.

## Normalized Eigenforms

> [!abstract] Definition (Normalized eigenform)
> 위 prime-index operators 모두의 common eigenvector인 nonzero cusp form $f$가 $a_1(f)=1$을 만족하면 normalized eigenform이라 한다.

첫 Fourier coefficient를 비교하면 $T_qf=a_q(f)f$ for $q\nmid N$, $U_qf=a_q(f)f$ for $q\mid N$이다. **Newform**은 추가로 new subspace에 속한다는 조건을 포함하므로 normalized eigenform과 같은 뜻으로 사용하지 않는다. 여기서는 newform theory를 전제로 하지 않는다.

> [!abstract] Standard fact (Coefficient field) — [증명된 정리]
> Normalized cuspidal Hecke eigenform의 coefficients와 nebentypus의 값들은 algebraic integers이고, 이들로 생성되는 field $K_f$는 number field이다. 이 사실의 증명은 이 문서의 범위 밖이며 외부 정리로 사용한다.

## Hecke Algebras

> [!abstract] Definition (Full and good-prime Hecke algebras)
> 고정한 $S=S_2(\Gamma_0(N),\varepsilon)$ 안에서 $1$과 모든 prime-index Hecke operators로 생성되는 $\operatorname{End}_{\mathbb C}(S)$의 $\mathbb Z$-subalgebra를 여기서는 full Hecke algebra라 부른다. 고정한 coefficient prime $\ell$에 대해 $1$과 $T_q$, $q\nmid N\ell$, 만으로 생성되는 subalgebra를 $\mathbb T^{\mathrm{good}}$라 쓴다.

“Generated”는 generators의 finite sums와 finite products 및 정수배로 얻는 operators라는 뜻이다. 이 정의는 이 문서의 convention이다. 문헌에 따라 coefficient ring을 확장하거나 diamond operators를 포함하는 등 정의가 달라지므로 확인해야 한다. 특히 원문의 completed local Hecke algebra와 $\mathbb T^{\mathrm{good}}$를 곧바로 동일시하지 않는다.

## Related Pages

- [[Theories/Algebra/ModularGaloisRepresentation|Modular Galois Representation]]
- [[Exercise/ModularityGPT/modularity_exercise_261207|Eigenforms and Residual Comparison: Exercises]]

## References

- Gabor Wiese, [Modular Galois Representations and Applications](https://math.uni.lu/~wiese/notes/2013-ModGalRepApp.pdf), version 6 April 2013, Lecture 3, §1, pp. 20–23; 특히 Definition 1.2와 “Hecke operators” 문단.

