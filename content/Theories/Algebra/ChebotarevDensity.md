---
title: Chebotarev Density
date: 2026-12-07
tags:
  - theory
  - algebra
  - number-theory
---

## Frobenius Conjugacy Classes

$M/K$는 finite Galois extension of number fields이고 $\Gamma=\operatorname{Gal}(M/K)$라 하자. $M/K$에서 unramified인 finite prime $v$와 그 위의 prime $w$를 선택한다. Arithmetic Frobenius $\operatorname{Frob}_w\in\Gamma$는 residue field에서 $x\mapsto x^{\#k_v}$로 작용하는 원소이다. $w$를 바꾸면 conjugate가 되므로 $v$에 의해 정해지는 것은 conjugacy class $[\operatorname{Frob}_v]$이다. 정확한 정의는 [[Theories/Algebra/DecompositionAndInertiaGroups|decomposition group·inertia group]] 문서를 따른다.

## Density Theorem

> [!abstract] Theorem (Chebotarev density) — [증명된 정리]
> $C\subset\Gamma$가 conjugacy class이면 $[\operatorname{Frob}_v]=C$인 unramified primes $v$의 집합은 Dirichlet density $\#C/\#\Gamma$를 갖는다.

여기서 prime set $A$의 Dirichlet density는 존재할 때 $s\to1^+$에서 $\bigl(\sum_{v\in A}(\#k_v)^{-s}\bigr)/\log(1/(s-1))$의 극한이다. 정리의 증명은 외부 입력으로 둔다. Source는 아래 Wiese의 Lecture 2, Theorem 1.8이다.

## Finite Exceptional Sets

> [!abstract] Allowed form of Chebotarev
> 위 $C$와 임의의 finite set $S$에 대해 $v\notin S$, $[\operatorname{Frob}_v]=C$인 unramified primes가 infinitely many 존재한다.

Finite set의 Dirichlet density가 $0$이고 $\#C/\#\Gamma>0$이므로 이 형태는 density theorem의 귀결이다. 따라서 미리 제외할 primes를 늘려도 각 conjugacy class를 실현할 수 있다.

## Class Functions and Quantifiers

Conjugate matrices는 같은 trace, determinant, characteristic polynomial을 갖는다. 따라서 Frobenius **class**에서 이 값들은 well-defined이다. Frobenius 원소를 모든 경우에 하나의 canonical element로 선택했다는 가정은 하지 않는다.

“Almost all primes”는 여기서 finite exceptional set 밖의 모든 primes라는 뜻이다. 선택한 finite list에서만 성립하는 명제와 구분한다. Finite list를 검사하여 전체 명제를 증명하려면 별도의 효과적인 판정 정리와 그 bound가 필요하다. Chebotarev 자체는 임의의 finite list를 충분한 검사 목록으로 만들어 주지 않는다.

## Related Pages

- [[Theories/Algebra/InfiniteGalois|Infinite Galois Theory]]
- [[Theories/Algebra/GaloisRepresentation#Frobenius Images|Frobenius Images]]
- [[Theories/Algebra/BrauerNesbitt|Brauer–Nesbitt]]
- [[Exercise/ModularityGPT/modularity_exercise_261207|Eigenforms and Residual Comparison: Exercises]]

## References

- Gabor Wiese, [Modular Galois Representations and Applications](https://math.uni.lu/~wiese/notes/2013-ModGalRepApp.pdf), Lecture 2, Definitions 1.7 and Theorem 1.8, pp. 16–17.

