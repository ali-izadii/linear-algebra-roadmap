# Step 4 — Vector Spaces and the Column Space 🏞️

> Goal: understand what a **vector space** is, what a **subspace** is, and the
> most useful subspace of all: the **column space** `C(A)`.

**Estimated time:** 6–8 hours · **Difficulty:** ⭐⭐⭐☆☆
**You need first:** [`03-elimination-lu.md`](03-elimination-lu.md)

---

## 🎯 What you will be able to do
- Say what a **vector space** is and the rules it must follow.
- Recognize **R²**, **R³**, and **Rⁿ**.
- Decide if a set of vectors is a **subspace** (or not), and explain why.
- Describe the **column space** `C(A)` of a matrix.
- Explain when `Ax = b` has a solution, using the column space.
- Test all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Vector space** | A set of vectors where you can add and scale and *stay inside*. |
| **Rⁿ** | All lists of `n` real numbers. R² is the plane, R³ is 3D space. |
| **Subspace** | A smaller space living inside a bigger one. Must contain `0`. |
| **Origin** | The zero point `0 = [0,0,...]`. Every subspace passes through it. |
| **Column space `C(A)`** | All linear combinations of the columns of `A`. |
| **Rank** | The number of independent columns (or rows). |
| **Independent** | Vectors where none is a combination of the others. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~2.5 hours*
- [ ] Watch **MIT 18.06 Lecture 5 — "Transposes, permutations, spaces Rⁿ"**
      (OCW / YouTube).
- [ ] Watch **MIT 18.06 Lecture 6 — "Column space and nullspace"**
      (OCW / YouTube). This is the key lecture for this step.
- [ ] Watch **3Blue1Brown — "Linear combinations, span, and basis vectors"**
      (great pictures of span).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 3.1 and 3.2**
      (spaces of vectors, the nullspace and column space).

> 🌟 Big idea: **`Ax = b` is solvable exactly when `b` lies in the column space
> of `A`.** This is the **column picture** from Step 1, said in new words.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **3Blue1Brown — Ch 2 "Linear combinations, span and basis vectors"** and **Ch 7 "Inverse matrices, column space and null space"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **MML book — §2.4 "Vector spaces" and §2.5 "Linear independence"** → https://mml-book.github.io/
- 🆓 **VMLS (Boyd) — Ch 5 "Linear independence" (§5.1 independence, §5.2 basis)** → https://web.stanford.edu/~boyd/vmls/
- 🆓 **Khan Academy — "Vectors and spaces" → "Subspaces and the basis for a subspace"** lessons → https://www.khanacademy.org/math/linear-algebra
- 🎥 **The Bright Side of Mathematics — Linear Algebra series, the "Vector spaces" and "Subspaces" videos** → https://www.youtube.com/@brightsideofmaths
- 🎓 **Stanford EE263 — Lecture 3 "Linear algebra review" (range/column space, nullspace, rank), notes set 3** → https://ee263.stanford.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**A vector space** is a set of vectors with two rules that always hold:
1. If `v` and `w` are inside, then `v + w` is inside (add and stay inside).
2. If `v` is inside and `c` is any number, then `c·v` is inside (scale and stay inside).

Together this means: every **linear combination** `c·v + d·w` stays inside.
A space must also contain the zero vector `0` (set `c = 0`).

**Rⁿ** is the most basic example. It is all lists of `n` real numbers.
- **R²** = the flat plane (all `[x, y]`).
- **R³** = full 3D space (all `[x, y, z]`).

**A subspace** is a space that lives *inside* a bigger space.
It must follow the same two rules, and so it **must contain `0`**.

Examples (in R³):
- ✅ A **line through the origin** is a subspace.
- ✅ A **plane through the origin** is a subspace.
- ✅ Just the single point `{0}` is a (tiny) subspace.
- ✅ All of R³ is a subspace of itself.

Non-examples:
- ❌ A **line NOT through the origin** is *not* a subspace (it misses `0`).
- ❌ The first quadrant (only `x ≥ 0`, `y ≥ 0`) is *not* a subspace
      (scale by `−1` and you leave it).

**The column space `C(A)`** is the most important subspace here.
It is **all linear combinations of the columns of `A`**.

If `A` has columns `c₁, c₂, c₃`, then `Ax` is just `x₁·c₁ + x₂·c₂ + x₃·c₃`.
So the column space is **every possible `Ax`**, which is **every `b` you can reach**.

> 🔑 So: **`Ax = b` has a solution ⟺ `b` is in the column space `C(A)`.**

The **rank** counts how many columns are truly independent. It tells you how
"big" the column space is — a line, a plane, or all of the space.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~1.5 hours*
Do these in your notebook.
- [ ] Build a matrix and form a column combination by hand:
  ```python
  import numpy as np
  A = np.array([[1, 0],
                [2, 1],
                [3, 2]])
  x = np.array([1, 1])
  print(A @ x)          # = 1*col1 + 1*col2
  ```
- [ ] Check if a given `b` is **reachable** (in the column space) using
      least squares and the **residual** (how far off the best fit is):
  ```python
  b = np.array([1, 3, 5])
  sol, res, rank, sv = np.linalg.lstsq(A, b, rcond=None)
  resid = np.linalg.norm(A @ sol - b)
  print("residual:", resid)   # ~0 means b IS in the column space
  ```
- [ ] Try a `b` that is **not** reachable (e.g. `b = [1, 0, 0]`) and see the
      residual become clearly bigger than `0`.
- [ ] Count independent columns with the rank:
  ```python
  print(np.linalg.matrix_rank(A))   # how many independent columns
  ```
- [ ] **(Optional) Visualize.** A 3×2 matrix has a column space that is a
      **plane** in R³ (if its 2 columns are independent). Make 200 random
      combinations of the 2 columns and 3D-scatter them — they fill a flat plane.
  ```python
  import matplotlib.pyplot as plt
  pts = (A @ np.random.randn(2, 200)).T
  ax = plt.figure().add_subplot(projection='3d')
  ax.scatter(pts[:,0], pts[:,1], pts[:,2]); plt.show()
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] Decide if each set is a **subspace**, and give a reason:
      (a) the line `y = 2x`; (b) the line `y = 2x + 1`; (c) all `[x, y]` with
      `x + y = 0`; (d) all `[x, y]` with `x ≥ 0`.
- [ ] Describe the **column space** of each matrix (a line, a plane, or all of R³):
      `[[1],[2],[3]]`, then `[[1,2],[0,0],[0,0]]`, then the 3×3 identity.
- [ ] For `A = [[1,1],[1,2],[1,3]]`, find **one `b` that IS** in the column space
      and **one `b` that is NOT**. Explain how you chose them.
- [ ] **From the MIT psets:** do Strang Section **3.1 and 3.2** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `in_column_space(A, b)` that returns `True`/`False` by checking the
      least-squares residual against a small tolerance.
- [ ] Write a function that takes a matrix and prints whether its column space is
      a line, a plane, or all of R³ (use `np.linalg.matrix_rank`).
- [ ] Make a random 3×2 matrix, then make a `b` that is **guaranteed** in the
      column space (pick any `x` and set `b = A @ x`). Confirm the residual is ~0.
- [ ] Compare `matrix_rank` for a matrix with 2 equal columns vs 2 different
      columns. Explain the result in one sentence.

---

## ✅ Can I do this? (self-check)
- [ ] I can state the **two rules** of a vector space.
- [ ] I can explain why a subspace **must contain `0`**.
- [ ] I can give a subspace and a non-subspace, with reasons.
- [ ] I can say what the **column space** is in one sentence.
- [ ] I can explain when **`Ax = b` is solvable** using the column space.
- [ ] I did all the labs and at least 4 homework problems.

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
⬅️ Back: [`03-elimination-lu.md`](03-elimination-lu.md) · ➡️ Next: [`05-nullspace.md`](05-nullspace.md)
