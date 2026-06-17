# Step 13 — Symmetric and Positive-Definite Matrices ⚖️

> Goal: meet the nicest matrices in the whole course. **Symmetric** matrices
> (`A = Aᵀ`) and **positive-definite** matrices. They have real eigenvalues,
> orthogonal eigenvectors, and "bowl-shaped" energy — the heart of optimization.

**Estimated time:** 7–9 hours · **Difficulty:** ⭐⭐⭐⭐☆
**You need first:** [`12-diagonalization.md`](12-diagonalization.md)

---

## 🎯 What you will be able to do
- Recognize a **symmetric** matrix (`A = Aᵀ`).
- State the **spectral theorem**: `A = Q Λ Qᵀ` with `Q` orthogonal.
- Say why symmetric matrices have **real** eigenvalues and **orthogonal** eigenvectors.
- Define a **positive-definite** matrix and test for it three ways.
- Connect positive-definite matrices to **bowl-shaped** cost functions.
- Check all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Transpose `Aᵀ`** | Flip a matrix over its diagonal (rows become columns). |
| **Symmetric** | A matrix equal to its own transpose: `A = Aᵀ`. |
| **Orthonormal** | Vectors that are perpendicular **and** each have length `1`. |
| **Orthogonal matrix `Q`** | Its columns are orthonormal, so `Qᵀ Q = I`. |
| **Spectral theorem** | A symmetric matrix factors as `A = Q Λ Qᵀ`. |
| **Positive definite** | Symmetric, and all eigenvalues are `> 0`. |
| **Positive semidefinite** | Symmetric, and all eigenvalues are `≥ 0` (zero is allowed). |
| **Pivot** | A leading nonzero number from each row during elimination. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~3 hours*
- [ ] Watch **MIT 18.06 Lecture 25 — "Symmetric matrices and positive definiteness"**
      (OCW / YouTube).
- [ ] Watch **MIT 18.06 Lecture 27 — "Positive definite matrices and minima"**.
- [ ] Watch **MIT 18.06 Lecture 28 — "Similar matrices and Jordan form"**
      (just lightly — get the main idea).
- [ ] Read Strang, **Sections 6.4 and 6.5**.

> 🌟 Big idea: **symmetric matrices are the friendly ones.** Their eigenvalues are
> real, and you can pick eigenvectors that are perfectly perpendicular. That makes
> them easy to work with and central to machine learning.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **MML book — §4.3 "Cholesky decomposition" + §4.4 "Eigendecomposition and diagonalization" (the symmetric case)** → https://mml-book.github.io/
- 🆓 **Gregory Gundersen — the blog post on "positive-definite matrices" (find it in his blog index)** → https://gregorygundersen.com/blog/
- 💻 **NumPy docs — `numpy.linalg.eigh` (symmetric/Hermitian) and `numpy.linalg.cholesky`** → https://numpy.org/doc/stable/reference/routines.linalg.html
- 🎥 **The Bright Side of Mathematics — the "Symmetric matrices / Spectral theorem" videos** → https://www.youtube.com/@brightsideofmaths
- 🎥 **Steve Brunton — eigendecomposition + quadratic forms / positive-definite videos** → https://www.youtube.com/@Eigensteve
- 🎓 **Stanford EE263 — Lecture 13 "Symmetric matrices, quadratic forms, matrix norm and SVD", notes set 13** → https://ee263.stanford.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**Symmetric matrix.** A matrix is symmetric when `A = Aᵀ`. The entry in row `i`,
column `j` equals the entry in row `j`, column `i`. Example:

```
A = [[2, 1],
     [1, 3]]      # A = Aᵀ
```

**The special gifts of symmetric matrices:**
1. **All eigenvalues are real** (no complex numbers).
2. **Eigenvectors can be chosen orthonormal** (perpendicular and length `1`).

Because of this, the diagonalization becomes very clean. The eigenvector matrix is
an **orthogonal matrix `Q`** (so `Q⁻¹ = Qᵀ`), and:

```
A = Q Λ Qᵀ
```

This is the **spectral theorem**. Notice we use `Qᵀ` instead of `Q⁻¹` — easier and
faster, since transposing is free.

**Positive-definite matrices.** These are symmetric matrices with one extra rule:
**all eigenvalues are `> 0`**. An equal way to say it:

```
xᵀ A x > 0   for every nonzero vector x
```

The number `xᵀ A x` is called the **energy**. Positive definite means the energy is
always positive.

**Three tests for positive definite** (all must hold):
- All **eigenvalues** are `> 0`.
- All **pivots** (from elimination) are `> 0`.
- All **upper-left determinants** are `> 0`.
  (Top-left `1×1`, then `2×2`, then `3×3`, ... — these are the "leading minors".)

**Why we care.** The energy `xᵀ A x` of a positive-definite matrix is a
**bowl-shaped** function. A bowl has exactly **one lowest point** — one minimum.
That is exactly what optimization and machine learning want: a single best answer
with no fake low spots to get stuck in.

**Positive semidefinite** is the gentler cousin: eigenvalues `≥ 0` (zero allowed).
The bowl can be flat in some direction instead of strictly curved.

> 🔭 Looking ahead: these matrices set up the **SVD** in the next step. The SVD
> uses `AᵀA`, which is always symmetric and positive semidefinite.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~2 hours*
Do these in your notebook.
- [ ] **Build a symmetric matrix** and check its gifts:
  ```python
  import numpy as np
  B = np.array([[2.0, 1.0],
                [1.0, 3.0]])
  print(np.allclose(B, B.T))          # symmetric? -> True
  vals, Q = np.linalg.eigh(B)         # eigh: for symmetric matrices
  print(vals)                         # all real
  print(np.allclose(Q.T @ Q, np.eye(2)))  # orthonormal eigenvectors -> True
  ```
- [ ] **Reconstruct** with `Q Λ Qᵀ`:
  ```python
  Lam = np.diag(vals)
  print(np.allclose(Q @ Lam @ Q.T, B))   # -> True
  ```
- [ ] **Test positive-definiteness** by eigenvalues:
  ```python
  print(np.all(vals > 0))   # True means positive definite
  ```
- [ ] **Cholesky factorization** works only if positive definite:
  ```python
  L = np.linalg.cholesky(B)   # succeeds for PD
  print(np.allclose(L @ L.T, B))
  # Now try a non-PD matrix and watch it fail:
  bad = np.array([[1.0, 2.0],
                  [2.0, 1.0]])   # eigenvalues 3 and -1
  try:
      np.linalg.cholesky(bad)
  except np.linalg.LinAlgError as e:
      print("Not positive definite:", e)
  ```
- [ ] **(Optional) Plot the bowl** `xᵀ A x` for a `2×2` PD matrix:
  ```python
  import matplotlib.pyplot as plt
  xs = np.linspace(-2, 2, 50)
  X, Y = np.meshgrid(xs, xs)
  Z = B[0,0]*X**2 + 2*B[0,1]*X*Y + B[1,1]*Y**2
  plt.contour(X, Y, Z, levels=20); plt.title("bowl: x^T A x"); plt.show()
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] Take a `2×2` symmetric matrix. Find its eigenvalues and eigenvectors and
      show the two eigenvectors are **perpendicular** (their dot product is `0`).
- [ ] Decide whether `[[2, 1], [1, 2]]` is **positive definite** using the
      **determinant test** (check the `1×1` and `2×2` upper-left determinants).
- [ ] Do the same test on `[[1, 2], [2, 1]]` and explain why it fails.
- [ ] Write the spectral theorem `A = Q Λ Qᵀ` in words: what is `Q`, what is `Λ`?
- [ ] **From the MIT psets:** do Strang Section **6.4** and **6.5** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `is_symmetric(A)` returning `True`/`False`.
- [ ] Write `is_positive_definite(A)` using the **eigenvalue** test.
- [ ] Write a second `is_pd_cholesky(A)` that tries `np.linalg.cholesky` and
      returns `True`/`False` from whether it raises an error. Confirm both agree.
- [ ] Generate a random `3×3` matrix `M`, then build `A = M.T @ M`. Confirm `A` is
      symmetric and positive semidefinite (all eigenvalues `≥ 0`).

---

## ✅ Can I do this? (self-check)
- [ ] I can tell if a matrix is symmetric.
- [ ] I can state the spectral theorem `A = Q Λ Qᵀ`.
- [ ] I know symmetric matrices have **real** eigenvalues and **orthogonal** eigenvectors.
- [ ] I can test positive-definiteness three ways.
- [ ] I can explain the "bowl with one minimum" idea.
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
⬅️ Back: [`12-diagonalization.md`](12-diagonalization.md) · ➡️ Next: [`14-svd.md`](14-svd.md)
