# Step 14 — The Singular Value Decomposition (SVD) 💎

> Goal: learn the **SVD**, the most important factorization in data science.
> It writes **any** matrix as a rotation, a stretch, and another rotation.

**Estimated time:** 8–10 hours · **Difficulty:** ⭐⭐⭐⭐⭐
**You need first:** [`13-symmetric-positive-definite.md`](13-symmetric-positive-definite.md)

---

## 🎯 What you will be able to do
- Write the SVD: `A = U Σ Vᵀ` for **any** matrix (any shape!).
- Say what `U`, `Σ` (capital sigma), and `V` mean.
- Explain the **singular values** `σ₁ ≥ σ₂ ≥ ... ≥ 0`.
- Connect the SVD to **eigenvalues** of `AᵀA` and `AAᵀ`.
- Find the **rank** from the singular values.
- Build a **best low-rank approximation** (compression / PCA idea).
- Do all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Factorization** | Writing one matrix as a product of simpler matrices. |
| **Orthogonal matrix** | A square matrix that only rotates or reflects. Its columns are perpendicular and length 1. `QᵀQ = I`. |
| **Singular value** | A stretch factor `σ` (sigma). Always `≥ 0`. Big = important. |
| **Σ (Sigma)** | A diagonal matrix holding the singular values, biggest first. |
| **Rank** | The number of **nonzero** singular values. The "true size" of the matrix. |
| **Low-rank approximation** | A simpler matrix that keeps only the biggest pieces. |
| **Diagonal** | Only the main slope has numbers; everything else is `0`. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~3h*
- [ ] Watch **MIT 18.06 Lecture 29 — "Singular value decomposition"** (OCW / YouTube).
- [ ] Watch **3Blue1Brown / a "Visual SVD" video**. Look for the
      **rotate → stretch → rotate** picture.
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 7.1 and 7.2**.

> 🌟 Big idea: The **modern MIT 18.06 (spring 2019) course is built AROUND the
> SVD.** It is the **most important factorization in data science**. Why?
> Because it **always exists** (for any matrix, any shape) and it is
> **numerically stable** (computers handle it well).

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- ⭐🆓 **David Austin (AMS Feature Column) — "We Recommend a Singular Value Decomposition" (read the whole article)** → https://www.ams.org/publicoutreach/feature-column/fcarc-svd
- 🆓 **MML book — §4.5 "Singular Value Decomposition" + §4.6 "Matrix Approximation" (low-rank)** → https://mml-book.github.io/
- 🆓 **Gregory Gundersen — "Singular Value Decomposition as Simply as Possible"** → https://gregorygundersen.com/blog/
- 💻 **NumPy docs — `numpy.linalg.svd` (note the `full_matrices` option)** → https://numpy.org/doc/stable/reference/routines.linalg.html
- ⭐🎥 **Steve Brunton — the "Singular Value Decomposition (SVD)" playlist, videos 1–6 (Overview, Matrix Approximation, Method of Snapshots, Dominant Correlations)** → https://www.youtube.com/@Eigensteve
- 🎓 **Stanford EE263 — Lecture 13 (SVD) + Lecture 14 "SVD applications", notes sets 13–14** → https://ee263.stanford.edu/
- 🎓 **UW — Brunton & Kutz, "Data-Driven Science & Engineering", Chapter 1 "Singular Value Decomposition (SVD)"** → https://databook.uw.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~1h*

**The SVD** breaks any matrix `A` into three simple parts:

```
A = U Σ Vᵀ
```

- **`V`** is **orthogonal** → a rotation (or reflection).
- **`Σ`** is **diagonal** → a pure stretch by the **singular values**.
- **`U`** is **orthogonal** → another rotation (or reflection).

**The singular values** sit on the diagonal of `Σ`:

```
σ₁ ≥ σ₂ ≥ ... ≥ 0     (always nonnegative, biggest first)
```

**Geometric meaning** (read this slowly):
Every matrix does the **same three steps** to a vector:
1. **Rotate** with `Vᵀ`.
2. **Stretch** along the axes by `σ₁, σ₂, ...` (this is `Σ`).
3. **Rotate** again with `U`.

So a matrix = **rotate → stretch → rotate**. That is *all* any matrix does.

**Connection to eigenvalues** (this is the secret):
- The **v's** (columns of `V`) are the **eigenvectors of `AᵀA`**.
- The **u's** (columns of `U`) are the **eigenvectors of `AAᵀ`**.
- Each **`σ = sqrt(eigenvalue)`** of `AᵀA`.

Why are the `σ` always `≥ 0`? Because `AᵀA` is **symmetric positive
semidefinite** (Step 13). Its eigenvalues are `≥ 0`, and the square root of a
nonnegative number is nonnegative.

**Rank from the SVD:**
The **number of nonzero singular values = the rank** of `A`.

**Why the SVD is so useful — low-rank approximation:**
The **biggest singular values carry the most information.**
You can write `A` as a sum of simple rank-1 pieces:

```
A = σ₁ u₁v₁ᵀ + σ₂ u₂v₂ᵀ + σ₃ u₃v₃ᵀ + ...
```

Keep only the **top k** pieces → you get the **best** rank-`k` approximation.
This is the foundation of **compression** and **PCA** (next step).

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~2.5h*
Do these in your notebook.
- [ ] Compute the SVD and look at the parts:
  ```python
  import numpy as np
  A = np.array([[3, 0], [4, 5]], dtype=float)
  U, S, Vt = np.linalg.svd(A)
  print("U =", U)
  print("singular values S =", S)   # a 1D list, biggest first
  print("Vt =", Vt)
  ```
- [ ] **Rebuild `A`** from the pieces and confirm it matches:
  ```python
  A_rebuilt = U @ np.diag(S) @ Vt
  print(np.allclose(A, A_rebuilt))   # should be True
  ```
- [ ] **Show `σ = sqrt(eigenvalues of AᵀA)`:**
  ```python
  eigvals = np.linalg.eigvalsh(A.T @ A)   # symmetric → use eigvalsh
  print("sqrt of eigenvalues:", np.sqrt(np.sort(eigvals)[::-1]))
  print("singular values   :", S)         # same numbers!
  ```
- [ ] **Count the rank** = singular values above a small tolerance:
  ```python
  tol = 1e-10
  rank = np.sum(S > tol)
  print("rank =", rank, " NumPy says:", np.linalg.matrix_rank(A))
  ```
- [ ] **Build a rank-k approximation** and measure the error:
  ```python
  def low_rank(U, S, Vt, k):
      return U[:, :k] @ np.diag(S[:k]) @ Vt[:k, :]

  B = np.random.rand(6, 6)
  U, S, Vt = np.linalg.svd(B)
  for k in [1, 2, 3, 6]:
      Bk = low_rank(U, S, Vt, k)
      err = np.linalg.norm(B - Bk)   # error shrinks as k grows
      print(f"k={k}  error={err:.4f}")
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~2h*
Do these on paper first, then check with code.
- [ ] Take a small `2×2` matrix `A`. Compute `AᵀA` by hand. Find its eigenvalues.
      Take the **square root** of each → these are the **singular values**.
- [ ] In your own words, explain the **rotate → stretch → rotate** picture.
- [ ] Explain **why** the singular values `σ` are always `≥ 0`.
      (Hint: `AᵀA` and "positive semidefinite".)
- [ ] Explain why the **rank** equals the number of nonzero singular values.
- [ ] **From the MIT psets:** do Strang Section **7.1** and **7.2** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~1h*
- [ ] Write `my_rank(A, tol=1e-10)` that uses `np.linalg.svd` and counts the
      singular values above `tol`. Test against `np.linalg.matrix_rank`.
- [ ] Write `rank_k(A, k)` that returns the best rank-`k` approximation.
- [ ] Make a `10×10` random matrix. Plot the singular values (`plt.plot(S)`).
      Notice they drop fast → most information is in the first few.
- [ ] Build a matrix with **exactly rank 2** (e.g. multiply a `4×2` by a `2×4`).
      Confirm only **two** singular values are nonzero.

---

## ✅ Can I do this? (self-check)
- [ ] I can write `A = U Σ Vᵀ` and say what each part does.
- [ ] I can explain the **rotate → stretch → rotate** picture.
- [ ] I know `σ = sqrt(eigenvalue of AᵀA)` and why `σ ≥ 0`.
- [ ] I can find the **rank** from the singular values.
- [ ] I can build a rank-`k` approximation and explain why it is useful.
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
⬅️ Back: [`13-symmetric-positive-definite.md`](13-symmetric-positive-definite.md) · ➡️ Next: [`15-applications-capstone.md`](15-applications-capstone.md)
