---
title: Modular Galois Representation
date: 2026-12-07
tags:
  - theory
  - algebra
  - modular-forms
  - galois-representations
---

## Coefficients and Local Notation

$f\in S_2(\Gamma_0(N),\varepsilon)$는 [[Theories/Algebra/ModularFormsAndHeckeOperators#Normalized Eigenforms|normalized cuspidal eigenform]]이고 $K_f$는 그 coefficient field라 하자. Prime $\ell$ 위의 prime ideal $\lambda$를 택하고 $L=K_{f,\lambda}$, $\mathcal O=\mathcal O_L$, $\mathfrak m=\mathfrak m_{\mathcal O}$, $k=\mathcal O/\mathfrak m$라 쓴다. $L$은 finite extension of $\mathbb Q_\ell$이고 $k$는 finite field of characteristic $\ell$이다. $\overline a$는 $a\in\mathcal O$의 $k$에서의 image이다.

## Finite-Order Galois Characters

Primitive $N$-th root of unity $\zeta_N$를 고르면 $\sigma(\zeta_N)=\zeta_N^{\chi_N(\sigma)}$로 continuous character $\chi_N:G_{\mathbb Q}\to(\mathbb Z/N\mathbb Z)^\times$를 정의한다. $\chi_N$은 primitive root의 선택에 의존하지 않는다. Number field embedding $K_f\hookrightarrow L$을 사용하여 $\varepsilon_G=\varepsilon\circ\chi_N:G_{\mathbb Q}\to\mathcal O^\times$를 정의한다. 문맥이 분명하면 $\varepsilon_G$도 $\varepsilon$로 쓴다.

$q\nmid N$에서 이 character는 unramified이고 arithmetic Frobenius에서 $\varepsilon_G(\operatorname{Frob}_q)=\varepsilon(q)$이다. Arithmetic convention과 $\ell$[[Theories/Algebra/GaloisRepresentation#Cyclotomic Character|-adic cyclotomic character]]의 convention을 함께 사용한다.

## Representation Attached to an Eigenform

> [!abstract] Theorem (Eichler–Shimura, weight 2) — [증명된 정리]
> 위 $f,\lambda$에 continuous representation $\rho_{f,\lambda}:G_{\mathbb Q}\to\operatorname{GL}_2(L)$이 붙는다. 이 representation은 $N\ell$을 나누는 primes 밖에서 unramified이고, 모든 primes $q\nmid N\ell$에 대해 $\operatorname{tr}\rho_{f,\lambda}(\operatorname{Frob}_q)=a_q(f)$ 및 $\det\rho_{f,\lambda}(\operatorname{Frob}_q)=\varepsilon(q)q$를 만족한다.

이 정리는 외부 정리로 사용하며, modular curve의 cohomology 또는 Jacobian으로부터 representation을 구성하는 증명은 여기서 제공하지 않는다. Wiles (1995), p. 445, Theorem 0.1의 weight $2$ case이다. 여기서 Frobenius는 [[Theories/Algebra/GaloisRepresentation#Frobenius Images|arithmetic convention]]이다. $q\mid N\ell$에서 이 good-prime 공식을 그대로 적용하지 않는다.

## Integral and Residual Representations

> [!abstract] Definition (An $\mathcal O$-lattice)
> $L^2$의 $\mathcal O$-lattice는 $L$-linear span이 $L^2$인 free rank $2$ $\mathcal O$-submodule $T$이다. $\rho_{f,\lambda}(\sigma)T=T$ for every $\sigma$이면 stable이라 한다. 이는 $\mathbb Z_\ell$[[Theories/Algebra/Lattice|-lattice 정의]]의 finite-coefficient-extension version이다.

Compact group의 continuous representation에는 stable lattice를 택할 수 있다는 표준 사실을 사용한다. $G_{\mathbb Q}$는 compact이므로 적용할 수 있다. $T$의 basis를 택하면 integral representation의 codomain은 $\operatorname{GL}_2(\mathcal O)$이다.

> [!abstract] Definition (Residual action before semisimplification)
> $r_{f,T}$는 $T/\mathfrak mT$ 위의 action $r_{f,T}(\sigma)(v+\mathfrak mT)=\rho_{f,\lambda}(\sigma)v+\mathfrak mT$이다. 이 quotient는 2-dimensional $k$-vector space이다. $r_{f,T}$와 $(r_{f,T})^{\mathrm{ss}}$는 구분해서 쓴다.

Coefficient residue field가 $\mathbb F_\ell$보다 클 수 있으므로 elliptic curve의 $E[\ell]$와 비교할 때에는 $E[\ell]\otimes_{\mathbb F_\ell}k$처럼 같은 coefficient field로 맞춘다. [[Theories/Algebra/ResidualRepresentation|Semisimplification]]과 [[Theories/Algebra/AbsoluteIrreducibility|scalar extension·absolute irreducibility]]의 정의를 참조한다.

## Quadratic Characters

Squarefree integer $D\ne1$에 대해 $\mathbb Q(\sqrt D)/\mathbb Q$의 quadratic character $\eta_D$는 $\sigma(\sqrt D)=\eta_D(\sigma)\sqrt D$로 정의한다. 값은 $\{\pm1\}$이고 finite Galois quotient를 통해 factorization하므로 연속이다.

Odd prime $q\nmid D$에 대해 $\eta_D(\operatorname{Frob}_q)=(D/q)$이다. 이는 quadratic field에서의 Frobenius를 기술하는 표준 사실로 사용한다. Legendre symbol $(D/q)$는 $D\bmod q$가 nonzero square이면 $1$, nonsquare이면 $-1$이다. Odd coefficient characteristic에서는 두 부호가 서로 다르다.

## Related Pages

- [[Theories/Algebra/ModularFormsAndHeckeOperators|Modular Forms and Hecke Operators]]
- [[Theories/Algebra/ChebotarevDensity|Chebotarev Density]]
- [[Theories/Algebra/BrauerNesbitt|Brauer–Nesbitt]]
- [[Exercise/ModularityGPT/modularity_exercise_261207|Eigenforms and Residual Comparison: Exercises]]

## References

- Andrew Wiles, [Modular elliptic curves and Fermat's Last Theorem](https://sites.math.rutgers.edu/~zeilberg/EM22/AW1995.pdf), Annals of Mathematics 141 (1995), 443–551, Introduction, p. 445, Theorem 0.1 및 직후의 lattice에 관한 문단.
- Gabor Wiese, [Modular Galois Representations and Applications](https://math.uni.lu/~wiese/notes/2013-ModGalRepApp.pdf), Lecture 3, §1의 Dirichlet characters 및 §2, Theorems 2.1–2.2, p. 24.

