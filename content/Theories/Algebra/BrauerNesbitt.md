---
title: Brauer–Nesbitt
date: 2026-12-07
tags:
  - theory
  - algebra
  - galois-representations
---

## Representations and Semisimplification

$k$는 field, $G$는 group, $V$는 finite-dimensional $k$-representation이라 하자. 이 문서의 정리는 representations의 algebraic structure에 관한 것이며, $G$가 topological group이면 사용하는 representations는 연속이라고 가정한다.

[[Theories/Algebra/ResidualRepresentation#Composition Series and Semisimplification|Composition series, simple module, semisimple representation과 semisimplification]]의 정의를 사용한다. $V^{\mathrm{ss}}$는 composition factors의 direct sum이고 isomorphism까지 well-defined이다. Composition length는 composition series에서 nonzero simple quotients의 개수이다. Semisimplification은 일반적으로 원래 module과 같지 않다.

## Characteristic-Polynomial Version

> [!abstract] Theorem (Brauer–Nesbitt) — [증명된 정리]
> $r_1,r_2:G\to\operatorname{GL}_n(k)$가 semisimple이고 모든 $g\in G$에 대해 $\det(XI_n-r_1(g))=\det(XI_n-r_2(g))$이면 $r_1$과 $r_2$는 $k$ 위에서 isomorphic이다.

이 판본은 arbitrary characteristic에서 사용할 수 있다. 정리 자체는 외부 입력으로 사용하며 증명은 이 문서에서 다루지 않는다. Source는 아래 Wiese의 Lecture 1, Theorem 2.9(1)이다.

## Trace Version

> [!abstract] Theorem (Trace version with hypotheses)
> 위와 같은 semisimple representations에서 $\operatorname{char}k=0$ 또는 $\operatorname{char}k>n$이면 모든 $g$에서의 trace equality만으로 isomorphism을 결론 내릴 수 있다.

이는 같은 Theorem 2.9(2)의 판본이다. Positive characteristic에서 trace equality와 characteristic-polynomial equality를 가정 확인 없이 서로 바꾸지 않는다. 이번 연습문제에서는 두 번째보다 첫 번째 판본을 사용한다.

## Applying the Theorem

정리의 결론은 지정한 coefficient field $k$ 위의 **semisimple** modules에 관한 것이다. 일반 module을 다루려면 composition factors 및 그 characteristic polynomials를 먼저 비교해야 한다. 원래 module로 되돌아갈 수 있는지는 추가로 검증할 사항이며, 아래 연습문제에서 다룬다.

서로 다른 coefficient fields 위의 representations를 비교할 때에는 먼저 공통 field로 scalar extension한다. [[Theories/Algebra/AbsoluteIrreducibility|Absolute irreducibility]]는 scalar extension에 관한 조건이며, Galois group을 subgroup으로 restrict하는 조건과 구분한다.

## Related Pages

- [[Theories/Algebra/ResidualRepresentation|Residual Representation]]
- [[Theories/Algebra/AbsoluteIrreducibility|Absolute Irreducibility]]
- [[Theories/Algebra/ChebotarevDensity|Chebotarev Density]]
- [[Exercise/ModularityGPT/modularity_exercise_261207|Eigenforms and Residual Comparison: Exercises]]

## References

- Gabor Wiese, [Modular Galois Representations and Applications](https://math.uni.lu/~wiese/notes/2013-ModGalRepApp.pdf), version 6 April 2013, Lecture 1, Theorem 2.9, pp. 10–11.
