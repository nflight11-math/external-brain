---
title: Semidirect Product
date: 2026-11-23
tags:
  - theory
  - algebra
  - group-theory
---

## Definition

$N,H$를 groups라 하고 $\alpha:H\to\operatorname{Aut}(N)$를 group homomorphism이라 하자.

> [!abstract] Definition (External semidirect product)
> **Semidirect product** $N\rtimes_\alpha H$는 underlying set $N\times H$에 multiplication $(n,h)(n',h')=(n\,\alpha(h)(n'),hh')$을 준 group이다. Identity는 $(1_N,1_H)$이며, inverse는 $(n,h)^{-1}=(\alpha(h^{-1})(n^{-1}),h^{-1})$이다.

Associativity는 $\alpha(hh')=\alpha(h)\alpha(h')$와 $N,H$의 associativity에서 따른다. $\alpha$를 생략할 때에도 어떤 action을 사용하는지 지정해야 한다. Action이 trivial이면 direct product가 된다.

## Additive Notation

$M$이 additive abelian group이고 $H$가 $M$의 automorphisms로 작용하면 multiplication은 $(x,h)(y,k)=(x+h y,hk)$이다. Identity는 $(0,1)$이고 inverse는 $(x,h)^{-1}=(-h^{-1}x,h^{-1})$이다.

특히 $A\in\operatorname{Aut}(M)$에 대해 $\langle A\rangle$가 $M$에 자연스럽게 작용한다. $M\rtimes\langle A\rangle$에서 $(x,A^a)(y,A^b)=(x+A^a y,A^{a+b})$이다. $\langle A\rangle$는 automorphism group 안의 실제 cyclic subgroup을 뜻한다.

## Projection and Topology

$M\hookrightarrow M\rtimes H$, $x\mapsto(x,1)$와 $M\rtimes H\to H$, $(x,h)\mapsto h$를 사용한다. 첫 map의 image는 normal subgroup이며 두 번째 map의 kernel이다.

$M$과 $H$가 topological groups이고 action $H\times M\to M$이 연속이면 product topology를 사용한 $M\rtimes H$는 topological group이다. Finite groups인 경우에는 discrete topology를 사용한다.

## Finite-Level Automorphisms

$M$이 finite free $\mathbb Z_\ell$-module이면 $M_n=M/\ell^nM$은 finite additive group이다. $A\in\operatorname{Aut}_{\mathbb Z_\ell}(M)$의 reduction $A_n$은 $M_n$의 automorphism이고 $\langle A_n\rangle$ 역시 finite이다. 따라서 $M_n\rtimes\langle A_n\rangle$는 finite group이다.

## Exercises

- [[Exercise/GaloisGPT/galois_representation_exercise_261130#Problem 3. Computing Cohomology from Frobenius|Continuous cocycles from finite-level semidirect products]]
