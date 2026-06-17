# Step 10 — Determinants 🔢

> Goal: understand the **determinant** — one number `det(A)` that tells you if a
> matrix is invertible, and what area or volume it scales space by.

**Estimated time:** 5–7 hours · **Difficulty:** ⭐⭐⭐☆☆
**You need first:** [`09-least-squares-qr.md`](09-least-squares-qr.md)

---

## 🎯 What you will be able to do
- Say what a **determinant** is and what `det(A) = 0` means.
- Compute a 2×2 determinant by hand with `ad − bc`.
- Use the main **properties** of determinants.
- Compute a 3×3 determinant with **cofactor expansion**.
- Explain the **geometric** meaning: `|det|` = area or volume.
- Do all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Determinant** | A single number `det(A)` you get from a square matrix. |
| **Invertible** | The matrix can be "undone" (it has an inverse). |
| **Singular** | The matrix is **not** invertible. This happens when `det = 0`. |
| **Cofactor** | A small signed determinant used to build a bigger one. |
| **Cofactor expansion** | A way to find `det` of a big matrix from smaller ones. |
| **Parallelogram** | The slanted box made by two vectors. Its area is `|det|`. |
| **Trace** | The sum of the diagonal numbers (used later). |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~2 hours*
- [ ] Watch **MIT 18.06 Lecture 18 — "Properties of determinants"**
      (OCW / YouTube). Focus on the **rules** that `det` follows.
- [ ] Watch **MIT 18.06 Lecture 19 — "Determinant formulas and cofactors"**.
- [ ] Watch **MIT 18.06 Lecture 20 — "Cramer's rule, inverse matrix, and volume"**.
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 5.1, 5.2, and 5.3**
      (properties, the big formula and cofactors, applications).

> 🌟 Big idea: **`det(A) = 0` means the matrix is singular.** The columns are
> **dependent**, the nullspace is bigger than just `0`, and the matrix squashes
> space flat (zero area / zero volume). This one fact links every chapter.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **3Blue1Brown — Ch 6 "The determinant"** and **Ch 12 "Cramer's rule, explained geometrically"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **MML book — §4.1 "Determinant and trace"** → https://mml-book.github.io/
- 🆓 **Immersive Linear Algebra — Chapter 7 "Determinants"** → http://immersivemath.com/ila/
- 🆓 **Khan Academy — "Matrix transformations" → "Determinants" (n×n determinants, properties)** → https://www.khanacademy.org/math/linear-algebra
- 🎥 **Dr. Trefor Bazett — "Determinants" videos (computing + properties)** → https://www.youtube.com/@DrTreforBazett
- 🎥 **The Bright Side of Mathematics — the "Determinant" series** → https://www.youtube.com/@brightsideofmaths

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~40 min*

**The determinant** is one number `det(A)` from a **square** matrix `A`.
It answers one big question: *is `A` invertible?*
- `det(A) ≠ 0` → `A` is **invertible**.
- `det(A) = 0` → `A` is **singular** (not invertible).

**The 2×2 formula** is the one to memorize:
```
A = [a  b]      det(A) = a·d − b·c
    [c  d]
```
Example: `[[1,2],[3,4]]` has `det = 1·4 − 2·3 = 4 − 6 = −2`.

**Key properties** (these make everything work):
1. `det(I) = 1` (the identity matrix has determinant `1`).
2. **Swap two rows** → the sign flips (`+` becomes `−`).
3. `det` is **linear in each row** (if you scale one row by `k`, `det` scales by `k`).
4. `det(AB) = det(A) · det(B)` (the product rule — very useful).
5. `det(Aᵀ) = det(A)` (transpose does not change it; so rows and columns are equal here).
6. If two rows are **equal**, then `det = 0` (a row swap changes nothing but must flip the sign, so it must be `0`).

**Cofactor expansion** finds `det` for bigger matrices. Pick a row. For each
entry, multiply it by the small determinant left when you delete its row and
column, and add a `+ − + −` sign pattern. Example for 3×3 along the top row:
```
det = a·det(M11) − b·det(M12) + c·det(M13)
```
where each `M` is the 2×2 matrix that is left.

**Geometric meaning** (the picture):
- In 2D, `|det|` = the **area** of the parallelogram made by the two columns.
- In 3D, `|det|` = the **volume** of the box made by the three columns.
- If `det = 0`, the area/volume is `0` → the vectors lie on a line or plane →
  they are **dependent**.

**Cramer's rule** and the **inverse formula** (`A⁻¹ = adj(A)/det(A)`) use
determinants to solve `Ax = b` and to invert `A`. They are nice **theory**, but
they are slow. In real code we use **elimination**, not these formulas.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~1.5 hours*
Do these in your notebook.
- [ ] Compute a 2×2 determinant by hand, then check with NumPy:
  ```python
  import numpy as np
  A = np.array([[1,2],[3,4]])
  print(np.linalg.det(A))   # ≈ -2.0
  ```
- [ ] Show the product rule `det(AB) = det(A)·det(B)`:
  ```python
  A = np.array([[1,2],[3,4]]); B = np.array([[2,0],[1,2]])
  print(np.linalg.det(A @ B), np.linalg.det(A)*np.linalg.det(B))
  ```
- [ ] Show a **singular** matrix has `det ≈ 0` (note: tiny, not exactly 0):
  ```python
  S = np.array([[1,2],[2,4]])   # second row = 2 × first row
  print(np.linalg.det(S))       # ≈ 0
  ```
- [ ] Show `|det|` equals the **area** of the parallelogram of the two columns.
      Compare to the hand area `|a·d − b·c|`:
  ```python
  A = np.array([[3,1],[0,2]])   # columns [3,0] and [1,2]
  print(abs(np.linalg.det(A)))  # area ≈ 6 = |3*2 - 1*0|
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1 hour*
Do these on paper first, then check with code.
- [ ] Compute the determinant of `[[2,1],[1,3]]`, `[[0,1],[1,0]]`, and `[[4,2],[2,1]]` by hand.
- [ ] Compute one 3×3 determinant by hand with **cofactor expansion**, e.g.
      `[[1,2,0],[0,3,1],[2,0,1]]`.
- [ ] Take any matrix with **two equal rows** and show its `det = 0`.
- [ ] Explain in one sentence why `det = 0` means the columns are **dependent**.
- [ ] **From the MIT psets:** do Strang Section **5.1** and **5.2** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~40 min*
- [ ] Write `det2(A)` for a 2×2 using `a*d − b*c` (no `np.linalg.det`). Test it.
- [ ] Write `is_invertible(A)` that returns `True`/`False` using the determinant.
      Be careful: compare to a small tolerance, not exactly `0`.
- [ ] Generate 5 random 2×2 matrices. Print each `det` and whether it is invertible.
- [ ] Pick two 2D vectors, draw the parallelogram with Matplotlib, and print its
      area from the determinant. Check the picture matches the number.

---

## ✅ Can I do this? (self-check)
- [ ] I can compute a 2×2 determinant by hand.
- [ ] I know that `det = 0` means **singular** and **dependent** columns.
- [ ] I can do a 3×3 cofactor expansion.
- [ ] I can explain `|det|` as area or volume.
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
⬅️ Back: [`09-least-squares-qr.md`](09-least-squares-qr.md) · ➡️ Next: [`11-eigenvalues.md`](11-eigenvalues.md)
