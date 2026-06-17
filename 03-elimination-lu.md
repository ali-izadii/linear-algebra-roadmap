# Step 3 — Solving Ax = b: Elimination and A = LU ⚙️

> Goal: learn how to **solve a system** `Ax = b` step by step with **elimination**,
> and how to write `A = LU` to solve fast for many right-hand sides.

**Estimated time:** 7–9 hours · **Difficulty:** ⭐⭐⭐☆☆
**You need first:** [`02-matrices.md`](02-matrices.md)

---

## 🎯 What you will be able to do
- Solve `Ax = b` by **Gaussian elimination** by hand.
- Explain what a **pivot** is and do **back-substitution**.
- Use **row exchanges** and a **permutation matrix** `P` when needed.
- Factor a matrix as `A = LU` and explain why it helps.
- Use the **transpose** `Aᵀ` and the rule `(AB)ᵀ = BᵀAᵀ`.
- Do all of this in NumPy / SciPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Elimination** | Make zeros below the pivots to get a simple triangle shape. |
| **Pivot** | The first non-zero number you use in each row to clear the column below. |
| **Back-substitution** | Solve from the bottom row up once the shape is a triangle. |
| **Permutation matrix (`P`)** | An identity matrix with rows swapped. It exchanges rows. |
| **Lower triangular (`L`)** | Zeros **above** the diagonal. Holds the multipliers. |
| **Upper triangular (`U`)** | Zeros **below** the diagonal. The result of elimination. |
| **Transpose (`Aᵀ`)** | Flip a matrix: rows become columns. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~3 hours*
- [ ] Watch **MIT 18.06 Lecture 2 — "Elimination with matrices"** (OCW / YouTube).
- [ ] Watch **MIT 18.06 Lecture 4 — "Factorization into A = LU"**.
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 2.2, 2.3, 2.6, 2.7**.

> 🌟 Big idea: **Elimination is just multiplying by simple matrices.** When you
> collect those steps, you get `A = LU`. Then solving `Ax = b` is two easy
> triangle solves.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **MML book — §2.3 "Solving systems of linear equations" (Gaussian elimination, row-echelon form)** → https://mml-book.github.io/
- 🆓 **VMLS (Boyd) — Ch 8 "Linear equations" (§8.1–8.3)** and the **"factor-solve" idea in §11.3** → https://web.stanford.edu/~boyd/vmls/
- 🆓 **Immersive Linear Algebra — Chapter 5 "Gaussian Elimination"** → http://immersivemath.com/ila/
- 🎥 **Professor Leonard — "Gaussian Elimination and Gauss-Jordan Elimination"** lecture → https://www.youtube.com/@ProfessorLeonard
- 🎥 **Dr. Trefor Bazett — "Row Echelon Form & RREF" + "LU Decomposition"** videos → https://www.youtube.com/@DrTreforBazett
- 🎓 **NPTEL / IIT — Linear Algebra course, the lectures on "Systems of equations & Gaussian elimination"** → https://nptel.ac.in/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**Gaussian elimination** makes zeros below the pivots, one column at a time.
Start with:
```
2x + 1y = 5
4x + 3y = 11
```
The first **pivot** is `2`. Row 2 has a `4`. The **multiplier** is `4 / 2 = 2`.
Subtract `2 × (row 1)` from row 2:
```
2x + 1y = 5
     1y = 1
```
Now it is a **triangle**. **Back-substitution:** the bottom says `y = 1`. Put
that in the top: `2x + 1 = 5`, so `x = 2`.

**A pivot** is the leading non-zero number you use in each row. Pivots must not
be zero. If a pivot is `0`, you do a **row exchange** (swap two rows).

**Permutation matrix `P`:** an identity matrix with rows swapped. Multiplying
by `P` swaps the rows of `A`. Example:
```
P = [ 0  1 ]    P·A   swaps the two rows of A
    [ 1  0 ]
```

**Elimination = multiply by `E` matrices.** Each step is an **elimination
matrix** `E`. Doing all steps: `E ... E · A = U`. Undoing them gives `A = LU`.

**The factorization `A = LU`:**
- `U` is **upper triangular** (the result of elimination).
- `L` is **lower triangular** and holds the **multipliers** you used (with `1`
  on the diagonal).

**Why `A = LU` is useful:** you can solve `Ax = b` for **many** `b` values fast.
Solve in two easy steps:
1. `L·c = b`  (forward, top to bottom)
2. `U·x = c`  (back, bottom to top)
Both are triangle solves, which are quick.

**Transpose `Aᵀ`:** flip rows and columns. If `A` is `2×3`, then `Aᵀ` is `3×2`.
A useful rule: `(A·B)ᵀ = Bᵀ·Aᵀ` (the order **flips**).

**When elimination needs help:** if a pivot is zero, swap rows first (use `P`).
If a whole column has no usable pivot, the system may have no single answer.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~2 hours*
Do these in your notebook.
- [ ] Solve a system directly:
  ```python
  import numpy as np
  A = np.array([[2,1],[4,3]], dtype=float)
  b = np.array([5,11], dtype=float)
  print(np.linalg.solve(A, b))   # should be [2, 1]
  ```
- [ ] Get the `P, L, U` factors and verify them:
  ```python
  import scipy.linalg as la
  P, L, U = la.lu(A)
  print(np.allclose(P @ L @ U, A))   # should be True
  ```
- [ ] Do the 2×2 elimination **by hand** (as in the notes), then confirm your
      answer with `np.linalg.solve`.
- [ ] Try the transpose and the flip rule:
  ```python
  print(A.T)                              # transpose
  B = np.array([[1,0],[2,1]], dtype=float)
  print(np.allclose((A @ B).T, B.T @ A.T))   # should be True
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] Solve a **3×3 system** by elimination on paper. Show each **pivot** and
      each multiplier, then back-substitute.
- [ ] Factor a small matrix into `L` and `U` by hand, for example
      `[[2,1],[4,3]]`. Check that `L·U` gives back the matrix.
- [ ] Write down a `P` that swaps row 1 and row 3 of a `3×3` matrix.
- [ ] **From the MIT psets:** do Strang Section **2.3 and 2.6** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `forward_sub(L, b)` that solves `L·c = b` for a lower-triangular `L`.
- [ ] Write `back_sub(U, c)` that solves `U·x = c` for an upper-triangular `U`.
- [ ] Combine them: use `scipy.linalg.lu` to get `P, L, U`, then solve `Ax = b`
      with your two functions and compare to `np.linalg.solve`.
- [ ] Make a matrix that **needs a row swap** (a zero pivot) and watch
      `scipy.linalg.lu` put a swap in `P`.

---

## ✅ Can I do this? (self-check)
- [ ] I can solve `Ax = b` by elimination by hand.
- [ ] I can explain a pivot and do back-substitution.
- [ ] I know why we sometimes swap rows (and what `P` does).
- [ ] I can explain why `A = LU` helps solve for many `b`'s.
- [ ] I know the rule `(AB)ᵀ = BᵀAᵀ`.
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
⬅️ Back: [`02-matrices.md`](02-matrices.md) · ➡️ Next: [`04-vector-spaces.md`](04-vector-spaces.md)
