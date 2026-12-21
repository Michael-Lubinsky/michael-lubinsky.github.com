Here is the Jekyll-compatible Markdown version. All mathematical expressions are surrounded by `$$`.

```markdown
# Riemann Zeta Function and Euler Product Formula

The Riemann zeta function is defined as an infinite sum:

$$
\boxed{\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}}
$$

It can also be represented as an infinite **product over all prime numbers**,
known as the **Euler product formula**, discovered by Leonhard Euler.

$$
\boxed{\zeta(s)=\prod_{p\text{ prime}}\frac{1}{1-p^{-s}}}
$$

Both representations converge for $$\operatorname{Re}(s)>1$$.

## Step-by-step derivation

Start with:

$$
\zeta(s)=1+\frac1{2^s}+\frac1{3^s}
+\frac1{4^s}+\frac1{5^s}+\frac1{6^s}+\cdots
$$

### Step 1. Eliminate multiples of 2

Multiply both sides by $$1/2^s$$:

$$
\frac1{2^s}\zeta(s)=
\frac1{2^s}+\frac1{4^s}+\frac1{6^s}
+\frac1{8^s}+\cdots
$$

Subtract this from the original equation:

$$
\left(1-\frac1{2^s}\right)\zeta(s)
=1+\frac1{3^s}+\frac1{5^s}
+\frac1{7^s}+\frac1{9^s}+\cdots
$$

All even numbers have disappeared!

### Step 2. Eliminate multiples of 3

Repeat the same operation using $$1/3^s$$:

$$
\begin{aligned}
&\left(1-\frac1{3^s}\right)
\left(1-\frac1{2^s}\right)\zeta(s) \\
&=1+\frac1{5^s}+\frac1{7^s}
+\frac1{11^s}+\frac1{13^s}
+\frac1{17^s}+\cdots
\end{aligned}
$$

All multiples of 2 and 3 have disappeared.

### Step 3. Continue with every prime number

Repeat for $$5,7,11,13,17,\ldots$$

| Operation | Remaining denominators |
|---|---|
| Original | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, … |
| Remove multiples of 2 | 1, 3, 5, 7, 9, 11, 13, 15, … |
| Remove multiples of 3 | 1, 5, 7, 11, 13, 17, 19, 23, 25, … |
| Remove multiples of 5 | 1, 7, 11, 13, 17, 19, 23, 29, … |
| Remove multiples of 7 | 1, 11, 13, 17, 19, 23, 29, … |
| Remove multiples of all primes | **1** |

Every integer greater than 1 has at least one prime divisor.

Therefore, in the limit:

$$
\left(1-\frac1{2^s}\right)
\left(1-\frac1{3^s}\right)
\left(1-\frac1{5^s}\right)
\left(1-\frac1{7^s}\right)
\cdots\zeta(s)=1
$$

Dividing both sides gives:

$$
\boxed{
\zeta(s)=
\frac1{1-2^{-s}}
\cdot\frac1{1-3^{-s}}
\cdot\frac1{1-5^{-s}}
\cdot\frac1{1-7^{-s}}
\cdots
}
$$

Or equivalently:

$$
\boxed{
\sum_{n=1}^{\infty}\frac1{n^s}
=
\prod_{p\text{ prime}}\frac{p^s}{p^s-1}
}
$$

## Alternative proof using geometric series

Recall the geometric series:

$$
\frac1{1-x}=1+x+x^2+x^3+\cdots
$$

Apply it to every prime factor:

$$
\begin{aligned}
\zeta(s)=&
\left(1+\frac1{2^s}+\frac1{2^{2s}}+\cdots\right)\\
&\times\left(1+\frac1{3^s}+\frac1{3^{2s}}+\cdots\right)\\
&\times\left(1+\frac1{5^s}+\frac1{5^{2s}}+\cdots\right)\\
&\times\cdots
\end{aligned}
$$

When we multiply these parentheses, every positive integer appears
exactly once because of the **Fundamental Theorem of Arithmetic**.

Every positive integer greater than 1 has a unique prime factorization.

For example:

$$
\frac1{12^s}=\frac1{2^{2s}}\cdot\frac1{3^s}
$$

$$
\frac1{30^s}=\frac1{2^s}\cdot\frac1{3^s}\cdot\frac1{5^s}
$$

$$
\frac1{100^s}=\frac1{2^{2s}}\cdot\frac1{5^{2s}}
$$

## Beautiful example for s = 2

Euler proved that:

$$
\zeta(2)=1+\frac14+\frac19+\frac1{16}+\cdots
=\frac{\pi^2}{6}
$$

Using the Euler product:

$$
\boxed{
\frac{\pi^2}{6}
=
\frac43\cdot
\frac98\cdot
\frac{25}{24}\cdot
\frac{49}{48}\cdot
\frac{121}{120}\cdots
}
$$

Or:

$$
\boxed{
\pi=\sqrt{6\prod_{p\text{ prime}}\frac{p^2}{p^2-1}}
}
$$

This is one of the most beautiful connections in mathematics between
**prime numbers, infinite series, and the geometry of a circle**.
```

This assumes your Jekyll site uses Kramdown with MathJax enabled.


## The Riemann zeta function is defined as an infinite sum:

\[
\boxed{\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}}
\]

It can also be represented as an infinite **product over all prime numbers**, known as the **Euler product formula**, discovered by Leonhard Euler.

\[
\boxed{\zeta(s)=\prod_{p\text{ prime}}\frac{1}{1-p^{-s}}}
\]

Both representations converge for \(\operatorname{Re}(s)>1\).

## Step-by-step derivation

Start with:

\[
\zeta(s)=1+\frac1{2^s}+\frac1{3^s}
+\frac1{4^s}+\frac1{5^s}+\frac1{6^s}+\cdots
\]

### Step 1. Eliminate multiples of 2

Multiply both sides by \(1/2^s\):

\[
\frac1{2^s}\zeta(s)=
\frac1{2^s}+\frac1{4^s}+\frac1{6^s}
+\frac1{8^s}+\cdots
\]

Subtract this from the original equation:

\[
\left(1-\frac1{2^s}\right)\zeta(s)
=1+\frac1{3^s}+\frac1{5^s}
+\frac1{7^s}+\frac1{9^s}+\cdots
\]

All even numbers have disappeared!

### Step 2. Eliminate multiples of 3

Repeat the same operation using \(1/3^s\):

\[
\left(1-\frac1{3^s}\right)
\left(1-\frac1{2^s}\right)\zeta(s)
\]

\[
=1+\frac1{5^s}+\frac1{7^s}
+\frac1{11^s}+\frac1{13^s}
+\frac1{17^s}+\cdots
\]

All multiples of 2 and 3 have disappeared.

### Step 3. Continue with every prime number

Repeat for \(5,7,11,13,17,\ldots\)

| Operation | Remaining denominators |
|---|---|
| Original | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, … |
| Remove multiples of 2 | 1, 3, 5, 7, 9, 11, 13, 15, … |
| Remove multiples of 3 | 1, 5, 7, 11, 13, 17, 19, 23, 25, … |
| Remove multiples of 5 | 1, 7, 11, 13, 17, 19, 23, 29, … |
| Remove multiples of 7 | 1, 11, 13, 17, 19, 23, 29, … |
| Remove multiples of all primes | **1** |

Every integer greater than 1 has at least one prime divisor.

Therefore, in the limit:

\[
\left(1-\frac1{2^s}\right)
\left(1-\frac1{3^s}\right)
\left(1-\frac1{5^s}\right)
\left(1-\frac1{7^s}\right)
\cdots\zeta(s)=1
\]

Dividing both sides gives:

\[
\boxed{
\zeta(s)=
\frac1{1-2^{-s}}
\cdot\frac1{1-3^{-s}}
\cdot\frac1{1-5^{-s}}
\cdot\frac1{1-7^{-s}}
\cdots
}
\]

Or equivalently:

\[
\boxed{
\sum_{n=1}^{\infty}\frac1{n^s}
=
\prod_{p\text{ prime}}\frac{p^s}{p^s-1}
}
\]

## Alternative proof using geometric series

Recall the geometric series:

\[
\frac1{1-x}=1+x+x^2+x^3+\cdots
\]

Apply it to every prime factor:

\[
\begin{aligned}
\zeta(s)=&
\left(1+\frac1{2^s}+\frac1{2^{2s}}+\cdots\right)\\
&\times\left(1+\frac1{3^s}+\frac1{3^{2s}}+\cdots\right)\\
&\times\left(1+\frac1{5^s}+\frac1{5^{2s}}+\cdots\right)\\
&\times\cdots
\end{aligned}
\]

When we multiply these parentheses, every positive integer appears exactly once because of the **Fundamental Theorem of Arithmetic** — every positive integer greater than 1 has a unique prime factorization.

For example:

\[
\frac1{12^s}=\frac1{2^{2s}}\cdot\frac1{3^s}
\]

\[
\frac1{30^s}=\frac1{2^s}\cdot\frac1{3^s}\cdot\frac1{5^s}
\]

\[
\frac1{100^s}=\frac1{2^{2s}}\cdot\frac1{5^{2s}}
\]

## Beautiful example for \(s=2\)

Euler proved that:

\[
\zeta(2)=1+\frac14+\frac19+\frac1{16}+\cdots
=\frac{\pi^2}{6}
\]

Using the Euler product:

\[
\boxed{
\frac{\pi^2}{6}
=
\frac43\cdot
\frac98\cdot
\frac{25}{24}\cdot
\frac{49}{48}\cdot
\frac{121}{120}\cdots
}
\]

Or:

\[
\boxed{
\pi=\sqrt{6\prod_{p\text{ prime}}\frac{p^2}{p^2-1}}
}
\]

This is one of the most beautiful connections in mathematics between **prime numbers, infinite series, and the geometry of a circle**.
