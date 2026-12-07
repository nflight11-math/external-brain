---
title: "Modularity Exercises 4 — Eigenforms and Residual Comparison"
date: 2026-12-07
tags:
  - exercise
  - elliptic-curves
  - galois-representations
  - modular-forms
---

## Notation

이번에는 $\mathbb Q$ 위에서 비교한다. $\ell\ge3$은 prime, $G_{\mathbb Q}=\operatorname{Gal}(\overline{\mathbb Q}/\mathbb Q)$이고 Frobenius는 arithmetic convention이다. [[Theories/Algebra/ResidualRepresentation|Residual representation과 semisimplification]], [[Theories/Algebra/AbsoluteIrreducibility|absolute irreducibility]], [[Theories/Algebra/GaloisRepresentation|unramified representation과 Frobenius]]의 정의를 사용한다.

$f\in S_2(\Gamma_0(N),\varepsilon)$는 [[Theories/Algebra/ModularFormsAndHeckeOperators#Normalized Eigenforms|normalized cuspidal eigenform]]이다. $\Gamma_0(N)$, nebentypus, cusp에서의 조건과 Fourier variable $u=e^{2\pi iz}$는 [[Theories/Algebra/ModularFormsAndHeckeOperators#Cusp Forms|Cusp Forms]]를, $T_q,U_q$의 normalization은 [[Theories/Algebra/ModularFormsAndHeckeOperators#Hecke Operators|Hecke Operators]]를 따른다. Coefficients는 $a_n(f)$로 쓴다.

$K_f$는 [[Theories/Algebra/ModularFormsAndHeckeOperators#Normalized Eigenforms|coefficient field]]이다. $\lambda\mid\ell$을 택하고 $L=K_{f,\lambda}$, $\mathcal O=\mathcal O_L$, $k=\mathcal O/\mathfrak m_{\mathcal O}$라 쓴다. $\overline a$는 $a\in\mathcal O$의 reduction이다. $\varepsilon$의 Galois character로서의 의미와 coefficient-field embedding은 [[Theories/Algebra/ModularGaloisRepresentation#Finite-Order Galois Characters|Finite-Order Galois Characters]]를 따른다.

다음 세 가지는 **증명된 외부 정리로 사용**한다. 각 링크의 가정과 진술을 적용한다.

- [[Theories/Algebra/ModularGaloisRepresentation#Representation Attached to an Eigenform|Eichler–Shimura의 weight 2 정리]]: $\rho_{f,\lambda}$ 및 good-prime trace·determinant의 입력. Stable $\mathcal O$-lattice $T$와 residual action의 표기는 [[Theories/Algebra/ModularGaloisRepresentation#Integral and Residual Representations|Integral and Residual Representations]]를 따른다.
- [[Theories/Algebra/ChebotarevDensity#Finite Exceptional Sets|Chebotarev의 finite-exceptional-set 판본]].
- [[Theories/Algebra/BrauerNesbitt#Characteristic-Polynomial Version|Brauer–Nesbitt의 characteristic-polynomial 판본]].

## Problem 1. From Hecke Eigenvalues to Frobenius Polynomials

**[알려진 정리의 가정 아래의 귀결]** 위 normalized eigenform $f$와 lattice $T$를 사용한다. $r_{f,T}:G_{\mathbb Q}\to\operatorname{GL}_k(T/\mathfrak m_{\mathcal O}T)$는 semisimplification 이전의 residual action이다.

1. $q\nmid N\ell$에서 $\det(XI_2-\rho_{f,\lambda}(\operatorname{Frob}_q))$, $\det(I_2-Z\rho_{f,\lambda}(\operatorname{Frob}_q))$를 계산하고, 첫 polynomial을 $r_{f,T}$에 대해 reduce하라. 이 과정이 lattice $T$에 의존하는지 구분하라.
2. 모든 $\sigma\in G_{\mathbb Q}$에 대해 $\det\rho_{f,\lambda}(\sigma)=\varepsilon(\sigma)\chi_\ell(\sigma)$임을 증명하라. Good primes에서의 equality를 전체 group으로 옮기는 논거를 명시하라. 두 characters의 quotient를 각 finite quotient $(\mathcal O/\mathfrak m_{\mathcal O}^n)^\times$에서 비교해도 된다.
3. $\mathbb T^{\mathrm{good}}$를 $S_2(\Gamma_0(N),\varepsilon)$의 endomorphisms 중 $1$과 모든 $T_q$, $q\nmid N\ell$, 로 생성되는 $\mathbb Z$-algebra라 하자. $Af=h_f(A)f$로 정의한 eigenvalue map $h_f:\mathbb T^{\mathrm{good}}\to\mathcal O$가 well-defined ring homomorphism임을 증명하라. $\overline h_f$의 kernel $\mathfrak m_f$가 maximal ideal임을 보여라. $\overline h_f$가 미리 정한 $k$ 전체로 surjective라고 가정하지 말라.

## Problem 2. Chebotarev and Residual Semisimplification

**[알려진 정리의 가정 아래의 귀결]** $k$는 finite field이고 $r_1,r_2:G_{\mathbb Q}\to\operatorname{GL}_2(k)$는 continuous representations라 하자. [[Theories/Algebra/ChebotarevDensity#Class Functions and Quantifiers|Finite set $S$ 밖의 모든 primes]]에서 두 representations는 unramified이며 모든 primes $q\notin S$에 대해 characteristic polynomials가 같다고 가정한다.

1. $H=\ker r_1\cap\ker r_2$가 open normal subgroup임을 보이고, $M=\overline{\mathbb Q}^{H}$ 및 quotient maps를 써서 두 representations를 하나의 finite Galois group $\operatorname{Gal}(M/\mathbb Q)$ 위에서 비교하라.
2. 모든 $g\in G_{\mathbb Q}$에서 characteristic polynomials가 같음을 증명하라. Chebotarev가 보장하는 것은 원소 자체의 equality인지 conjugacy class의 equality인지 구분하라.
3. $r_1^{\mathrm{ss}}\cong r_2^{\mathrm{ss}}$를 도출하라. Semisimplification이 characteristic polynomial을 보존하는 이유도 설명하라. 이어서 같은 $\rho_{f,\lambda}$의 서로 다른 stable lattices로 얻는 residual semisimplifications가 isomorphic임을 증명하라.

## Problem 3. Actual Isomorphism and the Limits of Prime Checks

**[증명된 사실 및 명시한 합동 가정 아래의 귀결]** $E/\mathbb Q:y^2=x^3-x+1$에 대해 [[Exercise/ModularityGPT/modularity_exercise_261116#Problem 3. Irreducibility and Absolute Irreducibility|앞선 문제]]의 $\overline\rho_{E,3}$이 absolutely irreducible이라는 결과를 사용하라. Good-prime polynomial $X^2-a_q(E)X+q$, $a_q(E)=q+1-\#\widetilde E(\mathbb F_q)$도 다시 증명하지 않고 사용한다.

1. $\ell=3$, $\varepsilon=1$인 문제 1의 eigenform $f$가 주어졌다고 가정하자. $E$의 bad primes와 $3N$의 prime divisors를 포함하는 finite set $S$ 밖의 **모든** primes에서 $\overline{a_q(f)}=a_q(E)\bmod3$이라고 가정하라. $E[3]\otimes_{\mathbb F_3}k\cong T/\mathfrak m_{\mathcal O}T$ as $k[G_{\mathbb Q}]$-modules임을 증명하라. Semisimplifications의 isomorphism을 실제 isomorphism으로 바꾸는 단계를 composition factors로 설명하라. 이것이 characteristic $0$ 표현의 isomorphism까지 증명하는지도 판정하라.
2. $C_3=\langle g:g^3=1\rangle$ 위에서 $g$를 각각 $I_2$, $\left(\begin{smallmatrix}1&1\\0&1\end{smallmatrix}\right)$로 보내는 두 $\mathbb F_3$-representations를 비교하라. 모든 elements에서 characteristic polynomials는 같지만 representations는 isomorphic이 아님을 증명하고, 1번에서 irreducibility가 쓰인 위치를 설명하라.
3. $\eta:G_{\mathbb Q}\to\{\pm1\}$를 $\mathbb Q(\sqrt{281})/\mathbb Q$의 nontrivial [[Theories/Algebra/ModularGaloisRepresentation#Quadratic Characters|quadratic character]]라 하자. $s_1=\mathbf1\oplus\mathbf1$, $s_2=\overline\eta\oplus\overline\eta$를 $\mathbb F_3$ 위에서 생각하라. 두 determinants 및 $5,7$에서의 Frobenius polynomials를 비교하고, $11$에서 두 representations를 구별하라. $q\ne281$인 odd prime에서 $\eta(\operatorname{Frob}_q)=(281/q)$를 사용해도 된다. 이를 통해 $5,7$에서의 일치와 1번의 가정 사이의 논리적 차이를 설명하라.

## Hints

### Problem 1

- **(1)** $2\times2$ matrix의 characteristic polynomial은 trace와 determinant로 쓴다. Integral matrix에서 coefficient reduction은 determinant와 교환한다.
- **(2)** Quotient character를 finite unit groups에 보낸 뒤, kernel의 fixed field에서 Chebotarev를 적용하라.
- **(3)** Eigenline 위에서 operators의 합과 곱을 계산하라. Finite field의 subring인 image를 조사하라.

### Problem 2

- **(1)** Finite discrete target을 사용하라. 두 kernels의 교집합으로 동시에 factorization하라.
- **(2)** Finite quotient의 임의의 conjugacy class를 선택하고 $S$ 밖에서 실현하라.
- **(3)** Invariant filtration에 맞춘 basis에서 matrices는 block upper triangular이다.

### Problem 3

- **(1)** 한쪽 semisimplification이 simple이면 다른 쪽의 composition length는 얼마인가?
- **(2)** $g$의 image에서 $I_2$를 뺀 matrix의 rank를 비교하라.
- **(3)** $281$을 $5,7,11$로 나눈 나머지와 각 finite field의 nonzero squares를 조사하라.

## References

- Andrew Wiles, [Modular elliptic curves and Fermat's Last Theorem](https://sites.math.rutgers.edu/~zeilberg/EM22/AW1995.pdf), Annals of Mathematics 141 (1995), 443–551: Introduction, p. 445, Theorem 0.1 및 이어지는 residual modularity와 lattice에 관한 문단; Chapter 2, §1, pp. 482–483, Theorem 2.1의 Corollary 1 이후의 Hecke-algebra-valued representation 설명. 이번 문제는 이 원문을 읽기 위한 준비 논증이며 $R=\mathbb T$를 증명하지 않는다.
- Gabor Wiese, [Modular Galois Representations and Applications](https://math.uni.lu/~wiese/notes/2013-ModGalRepApp.pdf), version 6 April 2013: Lecture 1, Theorem 2.9 (pp. 10–11); Lecture 2, Theorem 1.8 (p. 17); Lecture 3, Theorems 2.1–2.2 (p. 24).
