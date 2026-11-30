---
title: Topological Group Theory
tags:
  - theory
  - topology
  - topological-group
aliases:
  - Topological Group
---

## Definition and Basic Properties

> [!abstract] Definition (Topological group)
> $G$가 group이자 topological space라고 하자. Multiplication map $m:G\times G\to G$, $(x,y)\mapsto xy$와 inversion map $\iota:G\to G$, $x\mapsto x^{-1}$이 모두 continuous이면 $G$를 **topological group**이라고 한다.
> 여기서 $G\times G$에는 product topology를 부여한다. ^topological-group-def

### Relation of open and closed

> [!abstract] Proposition (Open and closed subgroups)
> $G$를 topological group, $H\le G$를 subgroup이라 하자. 다음이 성립한다. ^topological-group-open-closed
>
> 1. $H$가 open이면 closed이다.
> 2. $[G:H]<\infty$이고 $H$가 closed이면 $H$는 open이다.

> [!done]- 증명
> 임의의 $g\in G$에 대하여 left translation $L_g:G\to G$, $x\mapsto gx$는 continuous이며, inverse가 $L_{g^{-1}}$이므로 homeomorphism이다. 따라서 $H$가 open (각각 closed)이면 모든 left coset $gH$도 open (각각 closed)이다.
>
> 1.
>     $H$가 open이라고 하자. 그러면 $G\setminus H=\bigcup_{g\in G\setminus H}gH$는 open set들의 union이므로 open이다. 따라서 $H$는 closed이다.
> 2.
>     $[G:H]=n<\infty$이고 $H$가 closed라고 하자. $g_1=e,g_2,\ldots,g_n$을 서로 다른 left coset들의 representative로 택하면 $G\setminus H=\bigcup_{i=2}^{n}g_iH.$
>     오른쪽은 finite union of closed sets이므로 closed이다. 따라서 $H$는 open이다. $\square$

## Profinite Groups

### Definition

> [!abstract] Definition (Profinite group)
> Topological group $G$가 finite discrete groups의 inverse limit과 topologically isomorphic할 때, $G$를 **profinite group**이라고 한다. 즉,
> finite discrete groups의 inverse system $\{G_i,\pi_{ij}\}_{i\in I}$가 존재하여
> $$
> G\cong\varprojlim_{i\in I}G_i
> $$
> 가 topological group으로서 성립한다. ^profinite-group-def

### Equivalent Characterization of Profinite Group

> [!abstract] Theorem
> Topological group $G$에 대하여 다음은 동치이다. ^profinite-group-characterization
> 1. $G$ is a profinite group.
> 2. $G$ is compact, Hausdorff, and totally disconnected.
> 3. $G$ is compact and Hausdorff, and the open normal subgroups of $G$ form a neighborhood basis of the identity.

> [!done]- 증명
> - **1 $\Rightarrow$ 2.**
>     $G=\varprojlim_{i\in I}G_i$라고 하자. 각 $G_i$는 finite discrete group이므로 compact Hausdorff이다. Tychonoff's theorem에 의하여 product $\prod_{i\in I}G_i$도 compact Hausdorff이다.
>     Inverse limit은 product의 closed subgroup이므로 $G$ 역시 compact Hausdorff이다.
>     또한 서로 다른 두 원소 $x,y\in G$에 대하여, 어떤 $i\in I$에서 $\pi_i(x)\ne\pi_i(y)$이다. 이때 $\pi_i^{-1}(\{\pi_i(x)\})$는 $x$를 포함하고 $y$를 포함하지 않는 clopen set이다. 따라서 $G$는 totally disconnected이다.
>
> - **2 $\Rightarrow$ 3.**
>     Compact Hausdorff totally disconnected space는 clopen sets로 이루어진 basis를 가진다는 사실을 이용한다.
>     Identity $1$의 임의의 neighborhood $O$에 대하여 $1\in U\subseteq O$인 clopen set $U$를 택하자. $U$는 compact이고 multiplication은 continuous이므로, $1$의 symmetric open neighborhood $W$가 존재하여 $WU\subseteq U$이다.
>     $W=W^{-1}$이므로 모든 $w\in W$에 대하여 $wU=U$이다. 따라서
>     $$
>     H:=\{g\in G:gU=U\}
>     $$
>     는 $W$를 포함하는 subgroup이고, 특히 open subgroup이다. 또한 $e\in U$이므로 $H\subseteq U\subseteq O$이다.
>     $G$는 compact이고 $H$는 open이므로 $[G:H]<\infty$이다. 따라서
>     $$
>     N:=\bigcap_{g\in G}gHg^{-1}
>     $$
>     은 finitely many distinct conjugates의 intersection이며, open normal subgroup이다. 더욱이 $N\subseteq H\subseteq O$이다.
>     따라서 open normal subgroups는 identity의 neighborhood basis를 이룬다.
>
> - **3 $\Rightarrow$ 1.**
>     $\mathcal N(G)$를 $G$의 모든 open normal subgroups의 집합이라 하자. 각 $N\in\mathcal N(G)$는 open subgroup이므로 compactness에 의해 $[G:N]<\infty$이다. 따라서 $G/N$은 finite discrete group이다.
>     자연스러운 continuous homomorphism
>     $$
>     \varphi:G\longrightarrow\varprojlim_{N\in\mathcal N(G)}G/N
>     $$
>     을 생각하자.
>     Open normal subgroups가 identity의 neighborhood basis를 이루고 $G$가 Hausdorff이므로 $\bigcap_{N\in\mathcal N(G)}N=\{e\}$이다. 따라서 $\varphi$는 injective이다.
>     
>     또한 $\varphi(G)$가 inverse limit에서 dense임을 보이자.
>     임의의 $x=(x_N)_{N\in\mathcal N(G)}$와 $x$의 basic open neighborhood
>     $$
>     U=\{y\in X:y_{N_i}=x_{N_i},\ 1\le i\le r\}
>     $$
>     를 택하자. 여기서 $X:=\varprojlim_{N\in\mathcal N(G)}G/N$이다.
>     $N:=\bigcap_{i=1}^rN_i$라 두면 $N\in\mathcal N(G)$이고 $N\subseteq N_i$이다. 따라서 inverse limit의 compatibility condition에 의해
>     $$
>     \pi_{N,N_i}(x_N)=x_{N_i}
>     $$
>     가 모든 $i$에 대하여 성립한다.
>     $x_N\in G/N$이므로 $x_N=gN$인 $g\in G$를 택할 수 있다. 그러면
>     $$
>     gN_i=\pi_{N,N_i}(gN)
>     =\pi_{N,N_i}(x_N)=x_{N_i}
>     $$
>     이므로 $\varphi(g)\in U$이다. 따라서 $\varphi(G)$는 $X$에서 dense이다.
>     
>     한편 $G$가 compact이고 inverse limit이 Hausdorff이므로 $\varphi(G)$는 closed이다. 따라서 $\varphi$는 surjective이다.
>     결론적으로 $\varphi$는 compact space에서 Hausdorff space로의 continuous bijection이므로 homeomorphism이며, $G$는 profinite group이다. $\square$

### Basic Properties

> [!abstract] Proposition
> $G$를 profinite group이라 하고, $H\le G$를 subgroup이라 하자. 다음이 성립한다. ^profinite-group-basic-properties
> 1. $H$가 open이면 $H$는 closed이고 $[G:H]<\infty$이다.
> 2. $H$가 closed이고 $[G:H]<\infty$이면 $H$는 open이다.
> 3. 임의의 identity neighborhood $U$에 대하여 $N\subseteq U$인 open normal subgroup $N\trianglelefteq G$가 존재한다.
>     특히, $\mathcal N(G)$를 open normal subgroups의 집합이라 하면
>     $$
>     G\cong\varprojlim_{N\in\mathcal N(G)}G/N
>     $$
>     이 topological group으로서 성립한다.

> [!done]- 증명
> 1. $H$가 open이면 [[#Relation of open and closed|open subgroup은 closed]]이다.
>     또한 left cosets $\{gH:g\in G\}$는 $G$의 open cover를 이룬다. [$G$가 compact](#equivalent-characterization)이므로 finite subcover가 존재하고, 서로 다른 left cosets는 disjoint이므로 $[G:H]<\infty$이다.
> 2. $H$가 closed이고 $[G:H]<\infty$이면 [[#Relation of open and closed|finite index closed subgroup은 open]]이다.
> 3. [[#equivalent-characterization|Equivalent Characterization]]의 (3)에 의해 open normal subgroups는 identity의 neighborhood basis를 이룬다. 마지막 inverse limit 표현도 해당 정리의 증명에서 얻어진다. $\square$

> [!warning] Remark
> Profinite group에서 subgroup이 finite index를 가진다는 사실만으로 open임을 결론 내릴 수는 없다. 일반적으로 finite index subgroup이 open이기 위한 충분조건으로 closedness가 필요하다.

### Examples

1. $p$-adic integers $\mathbb Z_p$
    
    Prime $p$에 대하여 $p$-adic integers는 다음 inverse limit으로 주어진다. ^profinite-group-zp
    $$
    \mathbb Z_p\cong\varprojlim_{n\ge 1}\mathbb Z/p^n\mathbb Z.
    $$
    각 $\mathbb Z/p^n\mathbb Z$는 finite discrete group이므로, $\mathbb Z_p$는 addition에 대하여 profinite group이다.

2. $\widehat{\mathbb Z}$
    
    Integers의 profinite completion은 다음과 같이 주어진다. ^profinite-group-zhat
    $$
    \widehat{\mathbb Z}\cong
    \varprojlim_{n\ge 1}\mathbb Z/n\mathbb Z.
    $$
    여기서 inverse system은 divisibility relation에 의해 주어지며, $m\mid n$일 때 자연스러운 reduction map $\mathbb Z/n\mathbb Z\to\mathbb Z/m\mathbb Z$를 사용한다.

3. Galois group of an infinite Galois extension
    
    $L/K$를 Galois extension이라 하고, $\mathcal F$를 $L/K$의 finite Galois subextensions의 집합이라 하자. ^profinite-group-galois
    [[Theories/Algebra/InfiniteGalois#Krull Topology|Krull topology]]를 부여한 Galois group은 다음과 같이 표현된다.
    $$
    \operatorname{Gal}(L/K)
    \cong
    \varprojlim_{F\in\mathcal F}\operatorname{Gal}(F/K).
    $$
    각 $\operatorname{Gal}(F/K)$는 finite discrete group이므로 $\operatorname{Gal}(L/K)$는 profinite group이다.

## Topological generation

> [!abstract] Definition (Topological generating set and generator)
> Topological group $G$의 subset $S\subseteq G$가 $\overline{\langle S\rangle}=G$를 만족하면 $S$를 $G$의 **topological generating set**이라고 한다.
>
> 특히, $\{g\}$가 topological generating set인 $g\in G$를 $G$의 **topological generator**라고 한다.
> 
> Finite topological generating set을 갖는 topological group을 **topologically finitely generated**라고 한다.

### Examples

1. Discrete groups

    $G$가 discrete group이면 모든 subset이 closed이므로 $\overline{\langle S\rangle}=\langle S\rangle$이다.
    따라서 이 경우에는 topological generation과 ordinary group generation이 일치한다.

2. $p$-adic integers $\mathbb Z_p$

    Additive group $\mathbb Z_p$에서 $1$은 topological generator이다.
    실제로 $\langle1\rangle=\mathbb Z$이고 $\mathbb Z$는 $\mathbb Z_p$에서 dense하다.

    이를 확인하려면 각 $x\in\mathbb Z_p$와 $n\geq1$에 대해 basic open neighborhood $x+p^n\mathbb Z_p$가 정수를 포함함을 보이면 된다.
    $x$의 residue class modulo $p^n$을 나타내는 integer $m$을 택하면 $m\in x+p^n\mathbb Z_p$이다.

    한편 $\mathbb Z\neq\mathbb Z_p$이므로 $1$은 $\mathbb Z_p$를 ordinary group generation의 의미로 생성하지는 않는다.

> [!abstract] Proposition (Topological generators of $\mathbb Z_p$)
> Additive group $\mathbb Z_p$의 원소 $a$가 topological generator일 필요충분조건은 $a\in\mathbb Z_p^\times$, 즉 $a$가 unit인 것이다.

> [!done]- 증명
> $a\in\mathbb Z_p^\times$이면 multiplication map $x\mapsto ax$는 $\mathbb Z_p$의 homeomorphism이다.
> 따라서 dense subset $\mathbb Z$의 image $a\mathbb Z$도 dense하다. $\langle a\rangle=a\mathbb Z$이므로 $a$는 topological generator이다.
>
> 반대로 $a$가 unit이 아니면 $a\in p\mathbb Z_p$이다.
> 따라서 $\langle a\rangle\subseteq p\mathbb Z_p$이고, $p\mathbb Z_p$는 proper closed subgroup이므로 $\overline{\langle a\rangle}\subseteq p\mathbb Z_p\neq\mathbb Z_p$이다.
> 따라서 $a$는 topological generator가 아니다. $\square$

## Quotient Groups and Quotient Topology

$G$를 topological group, $N$을 normal subgroup이라 하고 $\pi:G\to G/N$을 canonical projection이라 하자.

> [!abstract] Definition (Quotient topology)
> $U\subset G/N$가 open일 필요충분조건을 $\pi^{-1}(U)$가 $G$에서 open인 것으로 정한다. 이를 **quotient topology**라 한다. 이 topology를 부여한 $\pi$는 continuous surjection이며 quotient map이다.

이 topology에서 $G/N$은 topological group이다. $N$이 closed이면 $G/N$은 Hausdorff이고, $G$가 profinite이며 $N$이 closed이면 $G/N$도 profinite이다.

> [!abstract] Proposition (Descent of continuous maps)
> Topological space $X$와 각 coset $gN$에서 일정한 함수 $f:G\to X$가 주어지면 $f=\bar f\circ\pi$인 유일한 함수 $\bar f:G/N\to X$가 존재한다. 이때 $\bar f$가 연속임과 $f$가 연속임은 동치이다.

> [!done]- 증명
> $\bar f(gN)=f(g)$로 정의한다. Coset에서 일정하므로 well-defined이고, $\pi$가 surjective이므로 유일하다. Open subset $U\subset X$에 대해 $f^{-1}(U)=\pi^{-1}(\bar f^{-1}(U))$이다. Quotient topology의 정의에 의해 오른쪽이 open임과 $\bar f^{-1}(U)$가 open임은 동치이다.

이 명제는 group homomorphism에 한정되지 않는다. Quotient group 위로 내려가는 cocycle의 연속성에도 적용된다. 관련 문제는 [[Exercise/GaloisGPT/galois_representation_exercise_261123#Problem 1. Inertia Invariants and Frobenius|inertia invariants]]와 [[Exercise/GaloisGPT/galois_representation_exercise_261123#Problem 2. Unramified Cohomology Classes|inflation and restriction]]을 참조한다.
