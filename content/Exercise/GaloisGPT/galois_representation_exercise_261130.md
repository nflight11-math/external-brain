---
title: "Galois Representation Exercises #4"
date: 2026-11-30
tags:
  - exercise
  - galois-representation
  - local-fields
  - galois-cohomology
---

## Notation

$p\ne\ell$을 primes, $K/\mathbb Q_p$를 finite extension, $k=\mathbb F_q$를 그 residue field라 하자. Algebraic closure $\overline K$와 valuation의 extension을 고정하고 $G_K=\operatorname{Gal}(\overline K/K)$라 쓴다. $I_K$ 및 projection $\pi:G_K\to G_k$는 [[Theories/Algebra/LocalField#Inertia and the Residue Galois Group|local inertia의 exact sequence]]를 따른다. 해당 절의 $G_K/I_K\cong G_k$와 $G_k\cong\widehat{\mathbb Z}$는 증명 없이 사용한다. Quotient에는 [[Theories/Topology/TopologicalGroup#Quotient Groups and Quotient Topology|quotient topology]]를 사용한다. $F\in G_k$는 $x\mapsto x^q$로 작용하는 arithmetic Frobenius이다.

$R=\mathbb Z_\ell$ 또는 $\mathbb Q_\ell$이고 coefficient modules에는 $\ell$-adic topology를 사용한다. Representations는 연속이라고 가정한다. Unramified representation과 $M^I$는 [[Theories/Algebra/GaloisRepresentation#Inertia Invariants|Inertia Invariants]]의 정의를, cocycles와 $\delta a(g)=ga-a$의 convention은 [[Theories/Algebra/ContinuousFirstCohomology|Continuous First Cohomology]]를 따른다.

세 문제는 모두 이미 증명된 사실을 다룬다. 첫 회차의 $G_k\cong\widehat{\mathbb Z}$ 및 finite target에 대한 연속 homomorphism의 구성, 11월 9일 회차의 finite-level reduction과 inverse limit, [[Exercise/GaloisGPT/galois_representation_exercise_261116|직전 회차]]의 cocycle·coboundary·extension을 사용한다. 아직 풀지 않은 문항의 결론은 가정하지 않는다.

## Problem 1. Inertia Invariants and Frobenius

$V$를 finite-dimensional continuous $\mathbb Q_\ell$-representation of $G_K$라 하자.

1. $V^I$가 $G_K$-stable subspace임을 증명하라. 특히 $g\in G_K$, $i\in I_K$, $v\in V^I$에 대해 $i(gv)=g((g^{-1}ig)v)$를 확인하고, 이 계산에서 normality가 쓰이는 위치를 설명하라.
2. $V^I$ 위의 action이 연속 representation $G_k\to\operatorname{GL}_{\mathbb Q_\ell}(V^I)$를 정의함을 증명하라. 또한 $V^I$가 $V$ 안의 모든 unramified $G_K$-stable subspaces를 포함함을 증명하라.
3. $F$의 lift $\widetilde F\in G_K$를 고를 때, $\widetilde F$의 $V^I$ 위의 action이 lift에 의존하지 않음을 증명하라. 여기서 정해지는 것은 $V$ 전체 위의 action인지, $V^I$ 위의 action인지 구별하라.

> [!tip]- 힌트
> $I_K$는 위 surjection의 kernel이다. Factorization의 연속성에는 quotient topology를 사용하라. 두 lifts의 quotient는 $I_K$에 속한다.

> [!done]- 증명
> 1.
>     $I_K$는 $\pi:G_K\to G_k$의 kernel이므로 normal subgroup of $G_K$이다.
>     따라서 임의의 $i\in I_K,$ $g\in G_K$에 대하여 $g^{-1}ig\in I_K$이므로, $v\in V^I$에 대하여 $i\cdot gv=g\cdot g^{-1}igv=gv$가 된다.
>     즉 $gv\in V^I$가 임의의 $g\in G_K,$ $v\in V^I$에 대하여 성립한다.
>     $V^I$는 $G_K$-subspace of $V$. $\square$
> 
> 2.
>     $\rho:G_K\to\operatorname{GL}(V^I)$를 주어진 representation $r:G_K\to \operatorname{GL}(V)$의 restriction이라고 하자.
>     $V$의 기저를 $V^I$의 기저를 확장하여 구성하였을 때, $\rho(g)$의 entry는 $r(g)$의 entry와 같다.
>     $r$이 연속이므로 $r(g)$의 entry는 모두 연속이며, $\rho(g)$도 그러하므로 $\rho$는 연속이 된다.
>     
>     또한 $\overline\rho:G_K/I_K\to \operatorname{GL}(V^I)$를 $\overline\rho:gI_K\to\rho(g)$로 두면 $\pi$가 quotient map이고 $\rho=\overline\rho\circ\pi$이므로 $\overline\rho$가 연속이다.
>     이를 $\overline\rho:G_k\to\operatorname{GL}(V^I)$로 해석해도 된다.
>     
>     만일 $W\subset V$가 unramified subrepresentation이면 임의의 $w\in W,i\in I_K$에 대하여 $iw=w$이므로 $w\in V^I$가 된다.
>     따라서 $W\subset V^I$. 그러므로 $V^I$는 maximal unramified subrepresentation of $V$가 된다. $\square$
> 
> 3.
>     만일 $\widetilde{F_1},\widetilde{F_2}\in G_K$가 $F\in G_k$의 lift이면 $\widetilde{F_1}=\widetilde{F_2}i$인 $i\in I_K$가 존재한다.
>     그러니 임의의 $v\in V^I$에 대해 $\widetilde{F_1}v=\widetilde{F_2}iv=\widetilde{F_2}v$이므로, action on $V^I$는 lift의 선택과는 관계가 없다.
>     
>     다만 action of $V$는 lift에 따라 달라질 수 있다.

## Problem 2. Unramified Cohomology Classes

$M$을 unramified finite free $R$-representation of $G_K$라 하고, $G_k$-module로도 생각한다. $\operatorname{inf}$와 $\operatorname{res}$는 [[Theories/Algebra/UnramifiedCohomology#Inflation|inflation]] 및 [[Theories/Algebra/UnramifiedCohomology#Restriction|restriction]] maps를 뜻한다. 여기서는 $\pi:G_K\to G_k$와 $I_K\subset G_K$에 적용하며, $H^1_{\mathrm{unr}}(G_K,M)$는 [[Theories/Algebra/UnramifiedCohomology#Unramified Classes|Unramified Classes]]의 정의를 따른다.

1. 두 maps가 well-defined $R$-linear maps임을 증명하라.
2. $\operatorname{inf}$가 injective이고 그 image가 $\ker(\operatorname{res})$임을 증명하라. 특히 $I_K$의 action이 trivial일 때 $[z|_{I_K}]=0$으로부터 $z(i)=0$이 모든 $i\in I_K$에 대해 성립하는 이유를 설명하라.
3. $R=\mathbb Q_\ell$, $M=\mathbb Q_\ell(\psi)$이고 $\psi|_{I_K}=1$이라고 하자. Continuous cocycle $z$가 주는 representation
   $\rho_z(g)=\begin{pmatrix}\psi(g)&z(g)\\0&1\end{pmatrix}$
   이 unramified일 필요충분조건이 $[z]\in H^1_{\mathrm{unr}}(G_K,M)$임을 증명하라. $z$를 cohomologous cocycle로 바꾸어도 이 조건이 변하지 않음을 직접 확인하라.

> [!tip]- 힌트
> $z|_{I_K}=0$이면 $z(gi)$를 계산하라. $G_K/I_K$로 내려간 함수의 연속성을 확인하라. $I_K$ 위의 모든 coboundaries는 어떤 함수인가?

> [!done]- 증명
> 1.
>     우선 $\operatorname{res},\operatorname{inf}$는 모두 $R$-linear map이다.
>     
>     또한 $\pi:G_K\to G_k$는 연속이므로 $z\in Z^1_{\operatorname{cont}}(G_k,M)$이면 $z\circ\pi$는 연속이다.
>     그리고 $(z\circ\pi)(gh)=z(\pi g)+\pi g\cdot z(\pi h)=(z\circ\pi)(g)+g\cdot (z\circ\pi)(h)$이므로 $z\circ\pi\in Z^1_{\operatorname{cont}}(G_K,M)$이다.
>     만일 $z\in B^1_{\operatorname{cont}}(G_k,M)$이면 $z=\delta m$인 $m\in M$이 존재한다.
>     이때 $(z\circ\pi)(g)=z(\pi g)=\pi g\cdot m-m=g\cdot m-m$이므로 $z\circ\pi\in B^1_{\operatorname{cont}}(G_K,M)$이다.
>     그러므로 $[z]\in H^1_{\operatorname{cont}}(G_k,M)$이면 $[z\circ\pi]\in H^1_{\operatorname{cont}}(G_K,M)$이다.
>     곧, $\operatorname{inf}:H^1_{\operatorname{cont}}(G_k,M)\to H^1_{\operatorname{cont}}(G_K,M)$은 well-defined.
>     
>     또한 자명하게 $z\in Z^1_{\operatorname{cont}}(G_K,M)\implies \left.z\right|_{I_K}\in Z^1_{\operatorname{cont}}(I_K,M)$와 $z\in B^1_{\operatorname{cont}}(G_K,M)\implies \left.z\right|_{I_K}\in B^1_{\operatorname{cont}}(I_K,M)$이 성립하므로, $\operatorname{res}: H^1_{\operatorname{cont}}(G_K,M)\to H^1_{\operatorname{cont}}(I_K,M)$도 well-defined. $\square$
> 
> 2.
>     $[z]\in H^1_{\operatorname{cont}}(G_k,M)$이 $\operatorname{inf}[z]=[z\circ\pi]=0$이라고 하자.
>     그러면 $z\circ\pi$가 coboundary이므로, 임의의 $g\in G_k$에 대하여 그 lift를 $\widetilde g\in G_K$라고 할 시 $z(g)=z(\pi\widetilde g)=\widetilde g\cdot m-m=g\cdot m-m$인 $m\in M$이 존재한다.
>     $z$ 역시 coboundary이므로 $[z]=0$이므로, $\ker\operatorname{inf}=0$이다.
>     곧, $\operatorname{inf}$는 injective. $\square$
>     
>     $[z]=\operatorname{inf}[\alpha]=[\alpha\circ\pi]$라고 하자.
>     $i\in I_K$에 대하여 $\pi(i)=1\in G_k$이고 $\alpha\in Z^1_{\operatorname{cont}}(G_k,M)$이므로 $\alpha(1)=\alpha(1\cdot 1)=\alpha(1)+1\cdot\alpha(1)=2\alpha(1)$이 된다.
>     즉 $0=\alpha(1)=z(i)$이므로 $\left.z\right|_{I_K}=0$.
>     $\operatorname{res}[z]=\left[\left.z\right|_{I_K}\right]=0$이므로 $\operatorname{im}\operatorname{imf}\subset\ker\operatorname{res}.$
>     
>     반대로 $[z]\in\ker\operatorname{res}$, 즉 $\left.z\right|_{I_K}\in B^1_{\operatorname{cont}}(I_K,M)$이라고 하자.
>     모든 $m\in M, i\in I_K$에 대해 $\delta m(i)=i\cdot m-m=0$이므로 임의의 $i\in I_K$에 대하여 $z(i)=0$이다.
>     $z(gi)=z(g)+g\cdot z(i)=z(g)$이므로, $\widetilde z:gI_K\mapsto z(g)$는 잘 정의된 cocycle이고 $z=\widetilde z\circ\pi$이다.
>     즉 $[z]=\operatorname{inf}[\widetilde z]$이다.
>     그러므로 $\ker\operatorname{res}\subset\operatorname{im}\operatorname{inf}$.
>     
>     즉 $\ker\operatorname{res}=\operatorname{im}\operatorname{inf}$이다. $\square$
> 
> 3.
>     $\rho_z$가 unramified, 즉 $I_K\subset\ker\rho_z$라고 하자.
>     그러면 이와 임의의 $i\in I_K$에 대하여 $\rho_z(i)$이 항등행렬임, $\left.z\right|_{I_K}=0$임이 모두 동치이다.
>     그러므로 $\operatorname{res}[z]=0$, 즉 $[z]\in H^1_{\operatorname{unr}}(G_K,M)$임도 동치이다. $\square$
>     
>     만일 $z,z'$이 cohomologous하면 $z'-z\in B^1_{\operatorname{cont}}(G_K,M)$이며, 따라서 $z'(g)-z(g)=g\cdot m-m=(\psi(g)-1)m$인 $m$이 존재한다.
>     $i\in I_K$에 대해서는 $\psi(i)-1=0$이므로 $z'(i)=z(i)=0$. 결론이 변하지는 않는다.

## Problem 3. Computing Cohomology from Frobenius

$M$을 unramified finite free $\mathbb Z_\ell$-representation of $G_K$라 하고 $A\in\operatorname{Aut}_{\mathbb Z_\ell}(M)$를 $F$의 action이라 하자. $M_n=M/\ell^nM$ 및 그 위의 automorphism $A_n$을 쓴다.

1. 임의의 $m\in M$에 대해 $z(F)=m$인 continuous cocycle $z:G_k\to M$가 유일하게 존재함을 증명하라. 존재성에는 finite group $M_n\rtimes\langle A_n\rangle$을 사용하라. Multiplication은 [[Theories/Algebra/SemidirectProduct#Additive Notation|Semidirect Product]]의 convention을 따른다. Finite-level maps의 compatibility와 inverse limit에서 얻는 함수의 연속성도 확인하라.
2. Evaluation $\operatorname{ev}:[z]\mapsto [z(F)]$이 $H^1_{\mathrm{unr}}(G_K,M)\cong M/(A-1)M$를 준다는 것을 증명하라. $V=M\otimes_{\mathbb Z_\ell}\mathbb Q_\ell$에 대해서도 $H^1_{\mathrm{unr}}(G_K,V)\cong V/(A-1)V$를 증명하고, coefficient inclusion이 주는 map을 이 두 quotients 사이의 map으로 설명하라.
3. $M=\mathbb Z_\ell e_1\oplus\mathbb Z_\ell e_2$, $s\ge1$이고 $A=\operatorname{diag}(1,1+\ell^s)$라 하자. Integral 및 rational unramified $H^1$과 그 사이의 map의 kernel을 계산하라. 또한 $z(F)=e_2$인 cocycle의 integral class의 order를 구하고, rational class가 0인지 판정하라.

> [!tip]- 힌트
> Finite group의 임의의 원소는 $G_k\cong\widehat{\mathbb Z}$에서 출발하는 연속 homomorphism의 $F$에서의 값으로 지정할 수 있다. Uniqueness에는 $F$의 정수 거듭제곱들이 dense임을 사용하라. Rational coefficient의 존재성에는 $\ell^{-N}M$을 사용하라.

> [!done]- 증명
> 1.
>     연속인 cocycle $z:G_k\to M$은 그의 topological generator $F$의 함숫값 $z(F)$에 의하여 유일하게 결정된다.
>     따라서 만일 $z(F)=m$인 $z\in Z^1_{\operatorname{cont}}(G_k,M)$이 존재한다면 유일하다.
>     
>     각 양의 정수 $n$에 대하여 $m_n=m\bmod\ell^nM$이라고 하자.
>     그러면 연속 homomorphism $f_n:G_k\to M_n\rtimes\langle A_n\rangle$을 $f_n(F)=(m_n,A_n)$이 존재한다.
>     $f_n(g)=(z_n(g),b_n(g))$라고 하면, $(z_n(gh),b_n(gh))=f_n(gh)=f_n(g)f_n(h)=(z_n(g)+b_n(g)z_n(h),b_n(g)b_n(h))$이므로 이의 첫 번째 좌표를 추출하였을 때 $z_n(gh)=z_n(g)+g\cdot z_n(h)$가 성립한다.
>     따라서 $z_n\in Z^1_{\operatorname{cont}}(G_k,M_n)$이다.
> 
>     또한 reduction은 $M_{n+1}\rtimes\langle A_{n+1}\rangle\to M_n\rtimes\langle A_n\rangle$을 유도하고 $(m_{n+1},A_{n+1})$을 $(m_n,A_n)$으로 보낸다.
>     그러므로 $\operatorname{red}_{n+1,n}\circ f_{n+1}=f_n$이며, 특히 $z_{n+1}(g)\bmod \ell^nM=z_n(g)$이다.
>     그러니 $z(g):=(z_n(g))_n\in\varprojlim M_n=M$이 잘 정의되고, 각 $z_n$이 연속이므로 $z$ 역시 그러하다.
> 
>     즉, $z(F)=m$인 $z\in Z^1_{\operatorname{cont}}(G_k,M)$가 존재한다. $\square$
> 
> 2.
>     Cocycle의 evaluation map $e:Z^1_{\operatorname{cont}}(G_k,M)\to M$을 $e:z\mapsto z(F)$라고 하자.
>     그러면 $\delta m\in B^1_{\operatorname{cont}}(G_k,M)$에 대하여, $e(\delta m)=\delta m(F)=F\cdot m-m=Am-m$이다.
>     그러므로 $\operatorname{ev}:[z]\mapsto z(F)+(A-1)M$이라고 할 수 있으며, 이는 **3-1**에서 보인 바와 같이 surjective이므로 by 1st isomorphism theorem, $\operatorname{ev}:Z^1_{\operatorname{cont}}(G_k,M)\to M/(A-1)M$은 isomorphism이다.
>     
>     또한 $\operatorname{inf}:H^1_{\operatorname{cont}}(G_k,M)\to\ker\operatorname{res}=H^1_{\operatorname{inr}}(G_K,M)$은 isomorphism이므로 이 둘의 합성으로부터 $H^1_{\operatorname{unr}}(G_K,M)\cong M/(A-1)M$을 얻을 수 있다. $\square$
>     
>     임의의 $v\in V$의 원소는 $\ell^{-N}m$ 꼴로 쓸 수 있다.
>     그러므로 $z(F)=v$인 continuous cocycle은 $z_m(F)=m$인 continuous cocycle $z_m$에 대하여 $\ell^{-N}z_m$으로 쓸 수 있으며 $Z^1_{\operatorname{cont}}(G_k,V)\cong V$로 볼 수 있다.
>     이때 coboundaries $Z^1_{\operatorname{cont}}(G_k,V)=(A-1)V$이며, 따라서 위와 같은 방식으로 evaluation map으로부터 $H^1_{\operatorname{unr}}(G_K,V)\cong V/(A-1)V$을 얻을 수도 있다. $\square$
>     
>     Coefficient inclusion이 주는 map은 $m+(A-1)M\mapsto m+(A-1)V$이다.
> 
> 3.
>     $A-1=\operatorname{diag}(0,\ell^{s})$이므로, $(A-1)M=\ell^s\mathbb Z_\ell e_2$가 된다.
>     따라서 $H^1_{\operatorname{unr}}(G_K,M)\cong M/\ell^s\mathbb Z_\ell e_2\cong\mathbb Z_\ell e_1\oplus(\mathbb Z_\ell/\ell^s)e_2$이 성립한다.
>     $\ell^s$는 $\mathbb Q_\ell$에서는 invertible이므로 $\ell^s\mathbb Q_\ell e_2=\mathbb Q_\ell e_2$이다.
>     그러므로 $H^1_{\operatorname{unr}}(G_K,V)\cong V/\mathbb Q_\ell e_2\cong\mathbb Q_\ell e_1$이 성립한다.
>     
>     이 identification 아래에서 coefficient map은 $(a,b+\ell^n\mathbb Z_\ell)\mapsto a$가 되므로 그 kernel은 정확하게 $(\mathbb Z_\ell/\ell^s)e_2$이 된다.
>     
>     마지막으로 $z(F)=e_2$인 cocycle의 integral class의 ordersms $\ell^s$이나, rational class는 $0$이다.
>     $\delta(\ell^{-s}e_2)(F)=(A-1)\ell^{-s}e_2=e_2$이기 때문에 $z=\delta(\ell^{-s}e_2)$이기 때문이다.

## Related Pages

- [[Theories/Algebra/LocalField|Local Field]]
- [[Theories/Algebra/GaloisRepresentation#Inertia Invariants|Inertia Invariants]]
- [[Theories/Algebra/ContinuousFirstCohomology|Continuous First Cohomology]]
- [[Theories/Algebra/UnramifiedCohomology|Unramified Cohomology]]
- [[Theories/Algebra/SemidirectProduct|Semidirect Product]]
- [[Theories/Topology/TopologicalGroup#Quotient Groups and Quotient Topology|Quotient Topology]]
