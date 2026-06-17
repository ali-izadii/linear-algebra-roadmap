# Step 7 — The Four Fundamental Subspaces 🗺️

> Goal: meet the **four subspaces** of a matrix and learn the **big picture**
> that ties the whole course together.

**Estimated time:** 7–9 hours · **Difficulty:** ⭐⭐⭐⭐☆
**You need first:** [`06-basis-dimension.md`](06-basis-dimension.md)

---

## 🎯 What you will be able to do
- Name the **four fundamental subspaces** of a matrix.
- Give the **dimension** of each one using the rank `r`.
- Say which space lives in `Rᵐ` and which lives in `Rⁿ`.
- Explain the two **perpendicular pairs**.
- Compute all four subspaces in SymPy and check them.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Column space `C(A)`** | All combinations of the **columns** of `A`. Lives in `Rᵐ`. |
| **Nullspace `N(A)`** | All `x` with `Ax = 0`. Lives in `Rⁿ`. |
| **Row space `C(Aᵀ)`** | All combinations of the **rows** of `A`. Lives in `Rⁿ`. |
| **Left nullspace `N(Aᵀ)`** | All `y` with `Aᵀy = 0`. Lives in `Rᵐ`. |
| **Rank `r`** | Number of independent columns = number of pivots. |
| **Perpendicular (⟂)** | At a 90° angle. Their dot product is `0`. |
| **Transpose `Aᵀ`** | Flip the matrix: rows become columns. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~3 h*
- [ ] Watch **MIT 18.06 Lecture 10 — "The four fundamental subspaces"**
      (OCW / YouTube).
- [ ] Watch **MIT 18.06 Lecture 11 — "Matrix spaces; rank 1; small world graphs"**.
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 3.5 and 3.6**
      (and take a quick **preview of Section 4.1** on perpendicular spaces).

> 🌟 Big idea: these four subspaces are the **central organizing picture of the
> whole course**. Almost everything later (projections, least squares, the SVD)
> sits on top of this one diagram. Learn it well.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **Strang — §3.5 "Dimensions of the Four Subspaces" + his one-page "The Big Picture of Linear Algebra"** → search *"Strang big picture four subspaces"*
- 🆓 **MML book — §2.6 "Basis and rank" + §2.7 "Linear mappings" (image = column space, kernel = null space)** → https://mml-book.github.io/
- 🆓 **MIT OCW 18.06 — Lecture 10 "The four fundamental subspaces" (video + lecture notes PDF)** → https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/
- 🆓 **Immersive Linear Algebra — Chapter 8 "Rank" + Chapter 9 "Linear Mappings"** → http://immersivemath.com/ila/
- 🎥 **Dr. Trefor Bazett — "The Four Fundamental Subspaces"** video → https://www.youtube.com/@DrTreforBazett
- 🎓 **Stanford EE263 — Lecture 3 "Linear algebra review" (range, nullspace, rank and their orthogonality), notes set 3** → https://ee263.stanford.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

Take an `m × n` matrix `A` with **rank** `r`. It has **four** subspaces.

**1. Column space `C(A)`** — in `Rᵐ`, dimension **`r`**.
All linear combinations of the columns. This is where `b` must live for
`Ax = b` to have a solution.

**2. Nullspace `N(A)`** — in `Rⁿ`, dimension **`n − r`**.
All `x` that solve `Ax = 0`.

**3. Row space `C(Aᵀ)`** — in `Rⁿ`, dimension **`r`**.
All combinations of the rows. Notice: **same dimension `r`** as the column
space. (Row rank = column rank. This is a beautiful fact.)

**4. Left nullspace `N(Aᵀ)`** — in `Rᵐ`, dimension **`m − r`**.
All `y` that solve `Aᵀy = 0`.

**The big picture (two perpendicular pairs).**
- In `Rⁿ`: the **row space ⟂ nullspace**. Their dimensions add up:
  `r + (n − r) = n`.
- In `Rᵐ`: the **column space ⟂ left nullspace**. Their dimensions add up:
  `r + (m − r) = m`.

"Perpendicular" means: take any vector from the row space and any vector from
the nullspace — their **dot product is `0`**.

**Rank-1 matrices.** A rank-1 matrix is one **column times one row**:
`A = u · vᵀ`. Every row is a multiple of `vᵀ`, every column is a multiple of
`u`. These are the simplest building blocks of all matrices.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~2 h*
Do these in your notebook.
- [ ] Choose a matrix and find its rank and the four dimensions:
  ```python
  import numpy as np, sympy as sp
  A = sp.Matrix([[1, 2, 3, 5],
                 [2, 4, 8, 12],
                 [3, 6, 7, 13]])
  m, n = A.shape
  r = A.rank()
  print("rank r =", r)
  print("dim C(A)   =", r,       "(in R^%d)" % m)
  print("dim N(A)   =", n - r,   "(in R^%d)" % n)
  print("dim C(A^T) =", r,       "(in R^%d)" % n)
  print("dim N(A^T) =", m - r,   "(in R^%d)" % m)
  ```
- [ ] Get a basis for each subspace:
  ```python
  print("Column space:", A.columnspace())
  print("Nullspace:   ", A.nullspace())
  print("Row space:   ", A.rowspace())
  print("Left null:   ", A.T.nullspace())   # nullspace of A transpose
  ```
- [ ] **Check the dimensions add up:**
  ```python
  assert r + (n - r) == n   # row space + nullspace fill R^n
  assert r + (m - r) == m   # column space + left null fill R^m
  print("dimensions OK")
  ```
- [ ] **Check perpendicularity.** Take one row-space vector and one nullspace
      vector and confirm their dot product is `0`:
  ```python
  row_vec  = A.rowspace()[0]
  null_vec = A.nullspace()[0]
  print(row_vec.dot(null_vec))   # should be 0
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 h*
Do these on paper first, then check with code.
- [ ] For the small matrix `A = [[1,2,3],[2,4,6]]`, find a **basis** of each of
      the four subspaces by hand. Give the four **dimensions**.
- [ ] For that same `A`, take a row-space vector and a nullspace vector and
      **verify by hand** their dot product is `0`.
- [ ] Write the rank-1 matrix `A = [1,2,3]ᵀ · [1,0,−1]` by hand. What is its
      rank? What is the dimension of its column space?
- [ ] **From the MIT psets:** do Strang Section **3.6** problems (a few of them).
      Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `four_dims(A)` that returns `(dim C(A), dim N(A), dim C(Aᵀ),
      dim N(Aᵀ))` using SymPy.
- [ ] For a random `3×5` matrix, print all four dimensions and check they add
      up correctly.
- [ ] Write `is_perpendicular(u, v)` and use it to confirm a row-space vector is
      perpendicular to every nullspace vector.
- [ ] Build a rank-1 matrix from `u @ v.T` (column times row) and confirm
      `np.linalg.matrix_rank` returns `1`.

---

## ✅ Can I do this? (self-check)
- [ ] I can name all four subspaces and where each lives (`Rᵐ` or `Rⁿ`).
- [ ] I know the dimension of each one in terms of `r`, `m`, and `n`.
- [ ] I can name the two perpendicular pairs.
- [ ] I can explain why this picture matters for the whole course.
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
⬅️ Back: [`06-basis-dimension.md`](06-basis-dimension.md) · ➡️ Next: [`08-projections.md`](08-projections.md)
