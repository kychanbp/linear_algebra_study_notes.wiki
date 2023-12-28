# Section 1.2 Vector Spaces
## Theorem 1.1 (Cancellation Law for Vector Addition)
If $x$, $y$, and $z$ are vectors in a vector space $V$ such that $x+z = y+z$, then $x=y$.

When I first started, I felt uncomfortable proofing something that looked elementary. In secondary school, we know immediately that the $z$ on both sides can be cancelled. By cancelling, we assumed there exists a **zero**. We can somehow guess that (VS 4) might be used. But, working out the textbook proof is also not easy.

$$x = x+(z+v) = (x+z)+v = (y+z)+v = y+(z+v) = y$$

We used (VS 4), (VS 3), and (VS 2) here.

**Corollary 1** The vector $0$ described in (VS 3) is unique.
This is a uniqueness proof. It is strongly suggested to read a book on proofwriting.

Since it is a corollary, we should be able to use the above theorem. Let $0$ and $0'$ be two distinct vectors.
$$0 + 0' = 0' + 0$$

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

The book uses *In particular* to give an example: $(-1)x = -x$. Knowing this $(-a)x = (a \cdot -1)x = a(-1x) = a(-x)$. It is interesting to note that $(-1)x$ and $-x$ mean two different things. The former means the scalar multiple of $x$ and the latter means the inverse of $x$.


