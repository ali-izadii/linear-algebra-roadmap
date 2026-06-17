# Step 6 — Independence, Basis, and Dimension 🧱

> Goal: learn what makes a set of vectors a **basis**, and what **dimension**
> and **rank** really mean.

**Estimated time:** 6–8 hours · **Difficulty:** ⭐⭐⭐☆☆
**You need first:** [`05-nullspace.md`](05-nullspace.md)

---

## 🎯 What you will be able to do
- Say if vectors are **linearly independent** or not.
- Explain **span**, **basis**, and **dimension** in simple words.
- Find the **rank** of a matrix and know what it counts.
- Connect independence to the **nullspace** (it contains only `0`).
- Check all of this in NumPy and SymPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Linear independence** | No vector is a combination of the others. The only way to mix them to `0` is with all-zero coefficients. |
| **Dependent** | Not independent. At least one vector is "extra" (a combination of the rest). |
| **Span** | All the points you can reach with linear combinations of the vectors. |
| **Basis** | A *smallest* set that spans the space. It is independent **and** spanning. |
| **Dimension** | The number of vectors in a basis = how many independent directions. |
| **Rank** | The number of independent columns of a matrix = number of pivots. |
| **Pivot** | The first nonzero number in a row after elimination. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~2.5 h*
- [ ] Watch **MIT 18.06 Lecture 9 — "Independence, basis, and dimension"**
      (OCW / YouTube).
- [ ] Watch **3Blue1Brown — "Linear combinations, span, and basis vectors"**
      (great pictures).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 3.4 and 3.5**
      (independence, basis, and dimension).

> 🌟 Big idea: a **basis** is the perfect set of vectors. Not too many (so they
> stay independent), not too few (so they still span). The size of every basis
> for a space is always the same number — that number is the **dimension**.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **3Blue1Brown — Ch 2 "Linear combinations, span and basis vectors"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **VMLS (Boyd) — Ch 5 "Linear independence" (§5.1 independence, §5.2 basis)** → https://web.stanford.edu/~boyd/vmls/
- 🆓 **MML book — §2.5 "Linear independence" and §2.6 "Basis and rank"** → https://mml-book.github.io/
- 🆓 **Immersive Linear Algebra — Chapter 8 "Rank"** → http://immersivemath.com/ila/
- 🆓 **Khan Academy — "Vectors and spaces" → "Subspace basis" and "Dimension of a subspace"** → https://www.khanacademy.org/math/linear-algebra
- 🎥 **The Bright Side of Mathematics — the "Basis" and "Dimension" videos** → https://www.youtube.com/@brightsideofmaths
- 🎓 **UT Austin LAFF — the "Linear Independence, Span, Basis" unit** → search *"LAFF edX"*

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**Linear independence.** Vectors `v1, v2, ..., vn` are **independent** if the
only way to write
`c1·v1 + c2·v2 + ... + cn·vn = 0`
is `c1 = c2 = ... = 0` (all zero). If you can do it with some nonzero `c`, they
are **dependent** — one vector is "hiding" inside the others.

**Span.** The **span** is everything you can reach by linear combinations. For
example, `[1,0]` and `[0,1]` span all of `R²` (the whole plane).

**Basis.** A **basis** is independent **and** spanning. It is the smallest set
that still fills the space. The plane `R²` needs exactly **2** vectors in a
basis. `R³` needs exactly **3**.

**Dimension.** The **dimension** is the number of vectors in a basis. It tells
you how many independent directions the space has. `dim(R²) = 2`,
`dim(R³) = 3`.

**Rank.** The **rank** `r` of a matrix is the number of **independent columns**
= the number of **pivots** = the dimension of the **column space**.

**The key link.** Columns of `A` are independent **exactly when** the nullspace
`N(A)` contains only the zero vector. Why? `Ax = 0` is the same as "a linear
combination of the columns equals `0`". If the only solution is `x = 0`, the
columns are independent.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~1.5 h*
Do these in your notebook.
- [ ] Find the rank of a matrix:
  ```python
  import numpy as np
  A = np.array([[1, 2, 3],
                [2, 4, 6],
                [1, 0, 1]])
  print(np.linalg.matrix_rank(A))   # how many independent columns?
  ```
- [ ] **Test independence:** put your vectors as columns, then check if the
      rank equals the number of vectors.
  ```python
  def independent(vectors):
      M = np.column_stack(vectors)
      return np.linalg.matrix_rank(M) == M.shape[1]

  print(independent([np.array([1,0]), np.array([0,1])]))   # True
  print(independent([np.array([1,2]), np.array([2,4])]))   # False
  ```
- [ ] **Get a basis** of the column space with SymPy:
  ```python
  import sympy as sp
  M = sp.Matrix([[1,2,3],[2,4,6],[1,0,1]])
  print(M.columnspace())   # list of basis vectors
  print(M.rank())          # the rank
  ```
- [ ] **Build a basis for R³** and verify it. Use `[1,0,0]`, `[0,1,0]`,
      `[0,0,1]`. Make matrix `B`, then solve `B x = [2,5,7]` and check the
      answer:
  ```python
  B = np.eye(3)
  x = np.linalg.solve(B, np.array([2,5,7]))
  print(x)   # [2. 5. 7.]
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 h*
Do these on paper first, then check with code.
- [ ] Decide if these 3 vectors are independent: `[1,0,0]`, `[1,1,0]`, `[1,1,1]`.
      (Solve `c1·v1 + c2·v2 + c3·v3 = 0`.)
- [ ] Find a **basis** and the **dimension** of the column space of
      `A = [[1,2],[2,4]]`. Then find a basis and dimension of its nullspace.
- [ ] Show that any **3 vectors in R²** must be **dependent**. (Hint: how many
      pivots can a matrix with 2 rows have?)
- [ ] **From the MIT psets:** do Strang Section **3.4** and **3.5** problems
      (a few of each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `rank_by_vectors(vectors)` that returns the rank of the matrix made
      from those vectors as columns.
- [ ] Write `is_basis_of_Rn(vectors, n)` that returns `True` only if the
      vectors are independent **and** there are exactly `n` of them.
- [ ] Generate 4 random vectors in `R³`. Check they are dependent (rank ≤ 3).
- [ ] For a random `4×6` matrix, print its rank and the dimension of its
      nullspace. Check that `rank + nullspace_dim = 6` (number of columns).

---

## ✅ Can I do this? (self-check)
- [ ] I can explain linear independence in one sentence.
- [ ] I know the difference between **span** and **basis**.
- [ ] I can say what **dimension** and **rank** count.
- [ ] I can connect independence to "nullspace is only `0`".
- [ ] I did all the labs and at least 3 homework problems.

---

## 📌 My resources (add your own)
| Link | What it helped with | Rating |
|---|---|---|
|  |  |  |
|  |  |  |

---

## 🗒️ My notes
<!-- Which Strang problems did you do? What confused you? -->


---
⬅️ Back: [`05-nullspace.md`](05-nullspace.md) · ➡️ Next: [`07-four-subspaces.md`](07-four-subspaces.md)
