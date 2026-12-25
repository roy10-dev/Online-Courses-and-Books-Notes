
# Course Name:   [Algorithmic Toolbox](https://www.coursera.org/learn/algorithmic-toolbox/home/welcome "Algorithmic Toolbox - Home Page. Opens in new tab.")

## Content: 

---
## Note 1: 
Let $f, g : \mathbb{N} \to \mathbb{R}_{\ge 0}$ (or more generally, real-valued functions defined on a neighborhood of $\infty$ in $\mathbb{R}$). We say that $f(n)$ is in $O(g(n))$—often written $f(n) = O(g(n))$ by abuse of notation—if:

$$\exists c > 0,\; \exists N \in \mathbb{N} \;\text{ such that }\; \forall n \ge N,\quad 0 \le f(n) \le c \cdot g(n)$$

![image](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcQIusBAVf5QWX_7PSfSimS-sQkXssDwjk_lqH8MwumV7E--CsqC1LGMXMZk4FUmODluSUDSA8NkT9KHFXY)

> In here $N$ is written as $n_0$.

### Related Asymptotic Classes

| Notation | Informal Role | Defining Condition (for $n \geq n_0$, non-negative $f, g$) |
| :--- | :--- | :--- |
| $O(g)$ | Asymptotic upper bound | $f(n) \leq c_2 g(n)$ for some $c_2 > 0$ |
| $\Omega(g)$ | Asymptotic lower bound | $f(n) \geq c_1 g(n)$ for some $c_1 > 0$ |
| $\Theta(g)$ | Asymptotic tight bound | $c_1 g(n) \leq f(n) \leq c_2 g(n)$ for some $c_1, c_2 > 0$ |

---

>> This equation is the formal mathematical definition of **Big-O Notation**:
>> $$f(n) = O(g(n)) \quad \text{or} \quad f \preceq g$$
>> If there exist constants $N$ and $c$ so that for all $n \ge N$, $f(n) \le c \cdot g(n)$.
> 
### Breaking Down Every Part

Think of this as saying **"$f(n)$ grows no faster than $g(n)$"** (up to a constant factor) once the input gets large enough.
  
- **$f(n)$**: The actual runtime (or number of operations) of your algorithm for an input of size $n$.
    
- **$g(n)$**: A simpler, clean bounding function you want to compare $f(n)$ against (like $n$, $n^2$, or $\log n$).
    
- **$c$ (Constant multiplier)**: A positive constant that lets you vertically scale $g(n)$ up. It absorbs hardware speed differences and constant coefficients in your code.
    
- **$N$ (Threshold)**: A starting point for the input size. Small inputs can behave weirdly (for example, initialization overhead), so Big-O only cares about what happens for all $n \ge N$.
    
- **$f(n) \le c \cdot g(n)$**: Once you pass the threshold $N$, the scaled function $c \cdot g(n)$ acts as a permanent **upper bound (ceiling)** that $f(n)$ never crosses.
    
- **$f \preceq g$**: Shorthand notation used in this course meaning "$f$ is asymptotically at most $g$."

### Concrete Example

Suppose an algorithm has the exact runtime:
  
$$f(n) = 3n + 10$$
We want to prove that $f(n) = O(n)$, so here $g(n) = n$.
  
To satisfy the definition, we just need to find **one** valid pair of constants $c$ and $N$ such that:
  
$$3n + 10 \le c \cdot n \quad \text{for all } n \ge N$$
**Step 1: Pick a value for $c$.**
Since the leading term is $3n$, pick a $c$ slightly bigger than $3$. Let's try **$c = 4$**.
  
**Step 2: Solve for $N$.**
Substitute $c = 4$ into the inequality:
  
$$3n + 10 \le 4n$$
Subtract $3n$ from both sides:
  
$$10 \le n$$
So, if we pick **$N = 10$**, the inequality holds true for every input size $n \ge 10$.
  
**Step 3: Check a few values.**
  

| **n**     | **f(n)=3n+10** | **c⋅g(n)=4n** | **f(n)≤4n?**   |
| --------- | -------------- | ------------- | -------------- |
| $n = 2$   | $16$           | $8$           | No (below $N$) |
| $n = 5$   | $25$           | $20$          | No (below $N$) |
| $n = 10$  | $40$           | $40$          | **Yes**        |
| $n = 100$ | $310$          | $400$         | **Yes**        |

Because we found **$c = 4$** and **$N = 10$** that work for all $n \ge 10$, we have formally proved:
  
$$3n + 10 = O(n)$$
>> Note: $c$ and $N$ aren't unique. For example, $c = 13$ and $N = 1$ also works, because $3n + 10 \le 3n + 10n = 13n$ for all $n \ge 1$.


### How to Know What $g(n)$ Will Be


To pick $g(n)$ from any runtime expression $f(n)$, follow two simple rules:


1. **Keep only the fastest-growing (dominant) term** and drop all smaller terms.

2. **Drop the constant multiplier** in front of that term.


Here is the standard growth-rate hierarchy from slowest to fastest:

$$1 \;\prec\; \log n \;\prec\; n \;\prec\; n \log n \;\prec\; n^2 \;\prec\; n^3 \;\prec\; 2^n \;\prec\; n!$$
Whatever term in your $f(n)$ sits **farthest to the right** in this order (without its coefficient) is your $g(n)$.


- $4n \log_2(n) + 7$ $\rightarrow$ dominant term is $4n \log_2(n)$ $\rightarrow$ drop constant $4$ (and log base) $\rightarrow$ **$g(n) = n \log n$**

- $n + \log_2(n) + \sin(n)$ $\rightarrow$ $n$ grows faster than $\log n$ and $\sin(n)$ $\rightarrow$ **$g(n) = n$**

- $3n^2 + 5n + 2$ $\rightarrow$ $n^2$ dominates $n$ and $2$ $\rightarrow$ drop constant $3$ $\rightarrow$ **$g(n) = n^2$**


_(Note: Technically, $O(g(n))$ is just an upper bound, so $3n + 10 = O(n^2)$ is also mathematically true—we just always choose the **tightest/closest** $g(n)$ so the bound stays useful.)_


### One More Example (Quadratic)

Let's use the example from the lecture:
  
$$f(n) = 3n^2 + 5n + 2$$
**Step 1: Find $g(n)$.**
Compare the three terms: $3n^2$, $5n$, and $2$. As $n$ gets huge, $n^2$ completely dominates $n$ and $2$. Drop the coefficient $3$, so:
  
$$g(n) = n^2$$
**Step 2: Find constants $N$ and $c$ so that $f(n) \le c \cdot g(n)$ for all $n \ge N$.**
We want to replace every lower-order term with $n^2$ so they are easy to combine.
  
As long as **$n \ge 1$**, we know that:
  

- $n \le n^2$ (so $5n \le 5n^2$)
    
- $1 \le n^2$ (so $2 \le 2n^2$)
    

Substitute those upper bounds in:
  
$$3n^2 + 5n + 2 \le 3n^2 + 5n^2 + 2n^2$$
Combine the terms on the right:
  
$$3n^2 + 5n + 2 \le 10n^2$$
**Step 3: Read off your constants.**
This gives us:
  

- **$c = 10$**
    
- **$N = 1$**
    

_(Quick shortcut: for any polynomial with positive terms, you can always just sum all the coefficients to get $c$, and set $N = 1$.)_
  
Because $f(n) \le 10 \cdot n^2$ holds for every $n \ge 1$, we have proved:
$$3n^2 + 5n + 2 = O(n^2)$$
