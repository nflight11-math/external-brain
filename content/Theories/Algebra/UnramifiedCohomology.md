---
title: Unramified Cohomology
date: 2026-11-23
tags:
  - theory
  - algebra
  - galois-representation
  - cohomology
---

$G$를 profinite group, $R=\mathbb Z_\ell$ 또는 $\mathbb Q_\ell$, $M$을 continuous $G$-action을 갖는 finite free $R$-module이라 하자. Coefficient module에는 $\ell$-adic topology를 사용한다. Cocycles와 coboundaries의 convention은 [[Theories/Algebra/ContinuousFirstCohomology|Continuous First Cohomology]]를 따른다.

## Restriction

> [!abstract] Definition (Restriction)
> Closed subgroup $H\subset G$에 대해 cocycle의 restriction으로 유도되는 map을 **restriction**이라 한다. 표기는 $\operatorname{res}_H^G:H^1_{\mathrm{cont}}(G,M)\to H^1_{\mathrm{cont}}(H,M)$이며, $[z]\mapsto[z|_H]$이다. Codomain의 coefficient module에는 $G$-action을 $H$에 제한한 action을 사용한다.

Restriction이 cohomology classes 위에서 well-defined인지는 cocycles와 coboundaries를 각각 restriction하여 확인한다. 이 확인은 [[Exercise/GaloisGPT/galois_representation_exercise_261130#Problem 2. Unramified Cohomology Classes|Problem 2]]에 포함되어 있다.

## Inflation

$N\subset G$를 closed normal subgroup이라 하고, 이 절에서는 $N$이 $M$에 trivial하게 작용한다고 가정한다. 그러면 $M$의 action은 $G/N$의 action으로 내려간다. $G/N$에는 [[Theories/Topology/TopologicalGroup#Quotient Groups and Quotient Topology|quotient topology]]를 사용한다. Projection을 $\pi:G\to G/N$이라 쓴다.

> [!abstract] Definition (Inflation with trivial subgroup action)
> $G/N$ 위의 cocycle과 $\pi$의 합성으로 유도되는 map을 **inflation**이라 한다. 표기는 $\operatorname{inf}:H^1_{\mathrm{cont}}(G/N,M)\to H^1_{\mathrm{cont}}(G,M)$이며, $[\bar z]\mapsto[\bar z\circ\pi]$이다.

이 정의에서는 $N$의 trivial action이라는 가정이 coefficient module을 그대로 사용하는 데 필요하다. General inflation에서는 $M^N$을 사용하지만 여기서는 위의 경우만 다룬다. Inflation의 well-definedness, injectivity 및 restriction과의 관계는 [[Exercise/GaloisGPT/galois_representation_exercise_261130#Problem 2. Unramified Cohomology Classes|Problem 2]]에서 증명한다.

## Unramified Classes

$K/\mathbb Q_p$를 finite extension이라 하고, $G_K$와 inertia group $I_K$는 [[Theories/Algebra/LocalField#Inertia and the Residue Galois Group|local inertia의 설정]]을 따른다. 이 절의 정의에서는 $I_K$가 $M$에 trivial하게 작용한다고 가정하지 않는다.

> [!abstract] Definition (Unramified first cohomology)
> **Unramified first cohomology**는 $H^1_{\mathrm{unr}}(G_K,M):=\ker(\operatorname{res}_{I_K}^{G_K})$이다. 즉, restriction이 $H^1_{\mathrm{cont}}(I_K,M)$에서 zero class가 되는 classes의 submodule이다.

$[z]$가 unramified라는 것은 $z|_{I_K}$가 coboundary라는 뜻이다. Representation 자체가 [[Theories/Algebra/GaloisRepresentation#Unramified Representations|unramified]]라는 조건과 그 representation을 coefficient로 하는 cohomology class가 unramified라는 조건은 서로 다른 대상에 대한 정의이다.

## Change of Coefficients

Continuous $G_K$-equivariant map $f:M\to M'$는 cocycles의 합성으로 cohomology map $[z]\mapsto[f\circ z]$를 유도한다. 합성과 restriction은 순서를 바꾸어도 같으므로 이 map은 $H^1_{\mathrm{unr}}(G_K,M)$을 $H^1_{\mathrm{unr}}(G_K,M')$으로 보낸다. 특히 inclusion $M\hookrightarrow M\otimes_{\mathbb Z_\ell}\mathbb Q_\ell$에 적용할 수 있다.

## Exercises

- [[Exercise/GaloisGPT/galois_representation_exercise_261130#Problem 2. Unramified Cohomology Classes|Inflation, restriction and extensions]]
- [[Exercise/GaloisGPT/galois_representation_exercise_261130#Problem 3. Computing Cohomology from Frobenius|Computing unramified first cohomology]]
