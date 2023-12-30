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

It is not necessary to verify all the axioms of a vector space. Because properties (VS1), (VS2), (VS5), (VS 6), (VS 7) and (VS 8) hold for all vectors in the vector space. These properties automatically hold for all vectors in any subset. If you cannot see it, just look closer. Those properties are not related to the internal structure. So, to prove a subset is a subspace, we only need to verify (VS3) and (VS4), and also the subset is closed under addition and scalar multiplication. In the defintion of a vector space, the Authur mentioned them in the first paragraph, although not using the exact technical terms.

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
