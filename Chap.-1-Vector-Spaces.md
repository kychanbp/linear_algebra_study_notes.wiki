# Section 1.2 Vector Spaces
## Definition
A vector space $V$ over a field $F$ consists of a set on which two operations (called addition and multiplication respectively) are defined so that for each pair of elements $x$, $y$, in $V$ there is a unique element $x+y$ in $V$, and for each element $a$ in $F$ and each element $x$ in $V$ there is a unique element $ax$ in $V$, such that the following conditions hold.
- (VS 1) For all $x$, $y$ in $V$, $x+y = y+x$
- (VS 2) For all $x,y,z$ in $V$, $(x+y)+z = x+(y+z)$
- (VS 3) There exists an element in $V$ denoted $0$ such that $x+0=x$ for each $x$ in $V$
- (VS 4) For each element $x$ in $V$ there exists an element $y$ in $V$ such that $x+y=0$
- (VS 5) For each element $x$ in $V$, $1x=x$
- (VS 6) For each pair of element $a,b$ in $F$ and each element $x$ in $V$, $(ab)x=a(bx)$
- (VS 7) For each element $a$ in $F$ and each pair of elements $x,y$ in $V$, $a(x+y)=ax+ay$
- (VS 8) For each element $a,b$ in $F$ and each element $x$ in $V$, $(a+b)x = ax + bx$

How can I remember all these? They are like muscle memory. It is surprising how many assumptions we have made when doing elementary algebra. The trick I used to remember them was categorisation. (VS1) and (VS2) are related to addiction. They said the order of the operands and operations do not matter. One interesting example is Rock-Paper-Scissors. The order of operands does not matter, for rock-paper = paper-rock. However, the order of operations does matter, for (rock-paper)-scissors $\neq$ rock-(paper-scissors). (VS3), (VS4), (VS5) are related to $0$ and $1$. They said $0$ exists, the inverse of $x$ exists, and $1$ does nothing to $x$. Finally, (VS 6), (VS 7) and (VS 8) are about multiplication and the relationship between multiplication and addition. They said the order of multiplication does not matter, and that multiplication can be distributed.

So, I remember there are two rules related to additiona. 3 rules related to $0$ and $1$. 3 rules related to multiplication.

## Theorem 1.1 (Cancellation Law for Vector Addition)
If $x$, $y$, and $z$ are vectors in a vector space $V$ such that $x+z = y+z$, then $x=y$.

When I first started, I felt uncomfortable proofing something that looked elementary. In secondary school, we know immediately that the $z$ on both sides can be cancelled. By cancelling, we assumed there exists a **zero**. We can somehow guess that (VS 4) might be used. But, working out the textbook proof is also not easy.

$$x = x+(z+v) = (x+z)+v = (y+z)+v = y+(z+v) = y$$

We used (VS 4), (VS 3), and (VS 2) here.

**Corollary 1** The vector $0$ described in (VS 3) is unique.
This is a uniqueness proof. It is strongly suggested to read a book on proofwriting.

Since it is a corollary, we should be able to use the above theorem. Let $0$ and $0'$ be two distinct vectors.
$$0 + 0 = 0' + 0$$

By Theorem 1.1, $0 = 0'$. Therefore $0$ is unique.

**Corollary 2** The vector $y$ described in (VS 4) is unique.

(VS 4) says, for each element $x$ in $V$ there exists an element $y$ in $V$ such that $x+y=0$. Let $y$, and $y'$ be two distinct vectors. Since $0$ is unique, 

$$x+y = x+y'$$

By Theorem 1.1, $y=y'$.

## Theorem 1.2
In any vector space $V$, the following statements are true:
* (a) $0x=0$ for each $x \in V$
* (b) $(-a)x = -(ax) = a(-x)$ for each $a \in \mathbb{F}$ and each $x \in V$
* (c) $a0 = 0$ for each $a \in \mathbb{F}$

To be honest, proving (a) was not easy if I didn't look at the proof. Turns out, to prove it, we need to use theorem 1.1
$$0x + 0x = (0+0)x = 0x = 0x + 0 = 0$$

Proving (b) was not easy either, even though I read the proof once. Similarly, we need to use theorem 1.1.

$ax + [-(ax)] =0$ by (VS 4) and also $ax + (-a)x =0$ by (VS 8). Then by Corollary 2 to Theorem 1.1, $-(ax) = (-a)x$.

The book uses *In particular* to give an example: $(-1)x = -x$. Knowing this $(-a)x = (a \cdot -1)x = a(-1x) = a(-x)$. It is interesting to note that $(-1)x$ and $-x$ mean two different things. The former means the scalar multiple of $x$ and the latter means the inverse of $x$. Knwoing this, we can prove $(-a)x = a(-x)$ by (VS 6).

It took me some time to prove (C). I know we need to use the cancellation law. But I didn't manage to find a way. In fact the answer is simple: $a0 = a(0+0) = a0 + a0$. Then $a0 = 0$.

# Section 1.3 Subspaces
## Definition
A subset $W$ of a vector space $V$ over a field $F$ is called a **subspace** of $V$ if $W$ is itself a vector space over $F$ with the operations of addition and scalar multiplication on $V$.

It is not necessary to verify all the axioms of a vector space. Because properties (VS1), (VS2), (VS5), (VS 6), (VS 7) and (VS 8) hold for all vectors in the vector space. These properties automatically hold for all vectors in any subset. If you cannot see it, just look closer. Those properties are not related to the internal structure. So, to prove a subset is a subspace, we only need to verify (VS3) and (VS4), and also the subset is closed under addition and scalar multiplication. In the defintion of a vector space, the Author mentioned them in the first paragraph, although not using the exact technical terms.

## Theorem 1.3
The theorem shows that the zero vector of $W$ must be the same as the zero vector of $V$, and that the additive inverse property is redundant.

Let $V$ be a vector space and let $W$ be a nonempty subset of $V$. Then $W$ is a subspace of $V$ if and only if the following conditions hold.
- (a) $0 \in W$ 
- (b) $x+y \in W$ whenever $x$ and $y$ are in $W$
- (c) $cx \in W$ whenever $c$ is a scalar and $x$ is in $W$

Proof. If $W$ is a subspace of $V$, then $W$ is a vector space. So (b), (c) hold. There exists a vector $0' \in W$ such that $x+0' = x$ for each $x \in W$. But also $x+0=x$. By the Cancellation Theorem, $0' = 0$. So (a) holds.

Conversely, suppose (a), (b), (c) hold. If the additive inverse of each vectors in $W$ lines in $W$, $W$ is a vector space of $V$. But if $x \in W$, then $-x \in W$ by (c) and Theorem 1.2. So $W$ is a subspace of $V$.

## Theorem 1.4
Any intersection of subspaces of a vector space $V$ is a subspace of $V$.

This theorem shows how to form a new subspace from other subspaces.

# Section 1.4 Linear Combinations and Systems of Linear Equations
## Definition
Let $V$ be a vector space over a field $F$ and let $S$ be a nonempty subset of $V$. A vector $v$ in $V$ is called a **linear combination** of the vectors in $S$ if there exists a finite number of vectors $v_1, v_2, \dots, v_n$ in $S$ and scalars $a_1, a_2, \dots, a_n$ in $F$ such that $v = a_1v_1 + a_2v_2 + \dots + a_nv_n$. The set of all linear combinations of the vectors in $S$ is denoted by $span(S)$. For convenience, we define $span(\emptyset) = \{0\}$.

The question of determining whether a vector can be expressed as a linear combination of other vectors can often be reduced to the problem of solving a system of linear equations. For example, to determine if the vector $(2,6,8)$ is a linear combination of the vectors $u_1 = (1,2,1)$, $u_2 = (-2,-4,-2)$, $u_3 = (0,2,3)$, $u_4 = (2,0,-3)$, and $u_5=(-3,8,16)$, we need to solve the system of linear equations $(2,6,8) = a_1(1,2,1) + a_2(-2,-4,-2) + a_3(0,2,3) + a_4(2,0,-3) + a_5(-3,8,16)$.

## Theorem 1.5
The span of any subset of a vector space $V$ is a subspace of $V$. Moreover, any subspace of $V$ that contains the subset must also contain the span of the subset.

The language here may be confusing. The first part talks about the span of a subset of a vector space. The secon part talks about the subspace of subset.

Recall Theorem 1.3. If the span of a subset ($S$) of a vector space $V$ is a subspace of $V$, then the $span(S)$ must:
- contain $0$
- if $x,y \in span(S)$, then $x+y \in span(S)$
- if $x \in span(S)$, and $c$ is a scalar, then $cx \in span(S)$

For the second part, let $W$ be the subspace, since $S\subseteq W$, if $w \in span(S)$, then $c_1w_1 + c_2w_2+...+c_nw_n \in W$ by the definition of subspace. So $span(S) \subseteq W$.

# Section 1.5 Linear Dependence and Linear Independence
## Definition
A subset $S$ of a vector space $V$ over a field $F$ is called **linearly dependent** if there exists a finite number of distinct vectors $v_1, v_2, \dots, v_n$ in $S$ and scalars $a_1, a_2, \dots, a_n$ in $F$, not all zero, such that $a_1v_1 + a_2v_2 + \dots + a_nv_n = 0$. If $S$ is not linearly dependent, then $S$ is called **linearly independent**.

The reason why we check whether the scalars of the equation is to save  ourselves some work from solving several different system of linear equations to determine whether each vector is a combination of the others.

## Theorem 1.6
Let $V$ be a vectr space,and let $S_1 \subseteq S_2 \subseteq V$. If $S_1$ is linearly dependent, then $S_2$ is linearly dependent.

**Corollary**
Let $V$ be a vector space, and let $S_1 \subseteq S_2 \subseteq V$. If $S_2$ is linearly independent, then $S_1$ is linearly independent.

## Theorem 1.7
Let $S$ be a linearly independent subset of a vector space $V$, and let $v$ be a vector in $V$ that is not in $S$. Then $S \cup \{v\}$ is linearly dependent if and only if $v \in span(S)$.

The theorem basically says by removing the vector $v$ from $S \cup \{v\}$, we get the same span as $S$ if $v$ can be written as a combination of vectors in $S$.