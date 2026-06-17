# Step 2 — Matrices and Matrix Multiplication 🔢

> Goal: understand what a **matrix** is, and what happens when you **multiply**
> matrices. See a matrix as a box of column vectors and as a function on space.

**Estimated time:** 6–8 hours · **Difficulty:** ⭐⭐☆☆☆
**You need first:** [`01-vectors.md`](01-vectors.md)

---

## 🎯 What you will be able to do
- Say what a matrix is, in numbers and as a table of column vectors.
- Explain "matrix times a vector" as a **linear combination of the columns**.
- See a matrix as a **function** that transforms space.
- Multiply two matrices and know the **four ways** to think about it.
- Know the **identity** matrix `I` and the **inverse** `A⁻¹`.
- Do all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Matrix** | A box of numbers in rows and columns. Also a table of column vectors. |
| **Shape** | The size of the matrix: rows × columns, like `2×3`. |
| **Identity (`I`)** | A matrix with `1` on the diagonal and `0` elsewhere. It changes nothing. |
| **Inverse (`A⁻¹`)** | The "undo" matrix. `A · A⁻¹ = I`, when it exists. |
| **Commutative** | When order does not matter. Matrix multiply is **NOT** commutative. |
| **Associative** | When grouping does not matter: `(AB)C = A(BC)`. This **is** true. |
| **Transform** | To move or change every point in space in the same rule. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~2.5 hours*
- [ ] Watch **MIT 18.06 Lecture 2 — "Elimination with matrices"**
      (OCW / YouTube). Focus on the **intro to matrices**.
- [ ] Watch **MIT 18.06 Lecture 3 — "Multiplication and inverse matrices"**.
- [ ] Watch **3Blue1Brown — "Linear transformations and matrices"** and
      **"Matrix multiplication as composition"** (great pictures).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 2.1–2.5**.

> 🌟 Big idea: **A matrix is a function.** It takes a vector in and gives a
> vector out. `A·x` is a **linear combination of the columns of `A`**. This
> connects back to Step 1.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **3Blue1Brown — Ch 3 "Linear transformations and matrices"** and **Ch 4 "Matrix multiplication as composition"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **VMLS (Boyd) — Ch 6 "Matrices" (§6.1–6.4), Ch 10 "Matrix multiplication", Ch 11 "Matrix inverses"** → https://web.stanford.edu/~boyd/vmls/
- 🆓 **MML book — §2.2 "Matrices" and §2.3 "Solving systems of linear equations"** → https://mml-book.github.io/
- 🆓 **Immersive Linear Algebra — Chapter 6 "The Matrix"** → http://immersivemath.com/ila/
- 🎥 **Dr. Trefor Bazett — "Matrix Multiplication" + "The Inverse of a Matrix"** videos → https://www.youtube.com/@DrTreforBazett
- 🎓 **UT Austin LAFF — the "Matrix-Vector Operations" and "Matrix-Matrix Multiplication" units** (free, Python-based) → search *"LAFF edX"*

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**A matrix** is a box of numbers. Example:
```
A = [ 1  2 ]
    [ 3  4 ]
```
You can read it as **two column vectors**: `[1,3]` and `[2,4]`.

**Matrix times a vector** is a **linear combination of the columns**:
```
[ 1  2 ] [ x ]   = x · [1] + y · [2]
[ 3  4 ] [ y ]         [3]       [4]
```
So `A·[2,1] = 2·[1,3] + 1·[2,4] = [4,10]`. This is the same idea as Step 1.

**A matrix is a function.** It transforms space. It can rotate, stretch, or
flip every point, all by the same rule.

**Four ways to see `A·B`:** (all give the same answer)
1. **Row times column:** each entry is a dot product (a row of `A` with a
   column of `B`).
2. **Matrix times each column:** `B`'s columns go in one at a time.
3. **Each row times matrix:** `A`'s rows go in one at a time.
4. **Sum of (column × row) pieces:** add up rank-1 pieces.

**Identity `I`:** like the number `1`. `A·I = A` and `I·A = A`.
```
I = [ 1  0 ]
    [ 0  1 ]
```

**Order matters!** `A·B` is usually **not** equal to `B·A`.
But grouping is fine: `(A·B)·C = A·(B·C)`.

**Inverse `A⁻¹`:** the "undo" matrix. `A·A⁻¹ = I`. It exists only for some
square matrices. The **Gauss-Jordan** idea finds it by reducing `[A | I]` to
`[I | A⁻¹]`.

**Shapes must match:** `(m×n)·(n×p) = (m×p)`. The inner numbers (`n`) must be
equal. The result is the outer numbers.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~1.5 hours*
Do these in your notebook.
- [ ] Build a matrix: `A = np.array([[1,2],[3,4]])`. Print its shape with
      `A.shape`.
- [ ] Learn the difference: `@` is **matrix multiply**, `*` is **element-by-element**.
  ```python
  A = np.array([[1,2],[3,4]])
  B = np.array([[5,6],[7,8]])
  print(A @ B)   # matrix product
  print(A * B)   # NOT a matrix product, just piece by piece
  ```
- [ ] Show `AB ≠ BA`:
  ```python
  print(A @ B)
  print(B @ A)   # different!
  ```
- [ ] Make the identity with `np.eye(2)` and check `A @ np.eye(2)` equals `A`.
- [ ] Find the inverse and check it:
  ```python
  Ainv = np.linalg.inv(A)
  print(np.allclose(A @ Ainv, np.eye(2)))   # should be True
  ```
- [ ] Show **matrix times vector = linear combination of columns**:
  ```python
  x = np.array([2,1])
  print(A @ x)                      # the matrix way
  print(2*A[:,0] + 1*A[:,1])        # the linear-combination way
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] Multiply two 2×2 matrices by hand:
      `[[1,2],[3,4]] · [[5,6],[7,8]]`.
- [ ] Find the inverse of a 2×2 by hand. Use the formula:
      `A⁻¹ = 1/(ad−bc) · [[d, −b], [−c, a]]` for `A = [[a,b],[c,d]]`.
      Try it on `[[1,2],[3,4]]`.
- [ ] Show a matrix that has **no inverse** (its `ad−bc = 0`), for example
      `[[1,2],[2,4]]`. Explain why the formula breaks.
- [ ] **From the MIT psets:** do Strang Section **2.4 and 2.5** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `my_matmul(A, B)` using loops (no `@`) and test it against `A @ B`.
- [ ] Write `is_inverse(A, B)` that checks if `A @ B` is close to `I`.
- [ ] Generate two random 3×3 matrices and confirm `AB ≠ BA` and
      `(AB)C = A(BC)`.
- [ ] Make a 2×2 matrix that **rotates** by 90°, apply it to `[1,0]`, and check
      you get `[0,1]`.

---

## ✅ Can I do this? (self-check)
- [ ] I can explain "matrix times vector" as a linear combination of columns.
- [ ] I can multiply two small matrices by hand.
- [ ] I know what `I` and `A⁻¹` do.
- [ ] I know that `AB ≠ BA` but `(AB)C = A(BC)`.
- [ ] I know which shapes can multiply: `(m×n)(n×p)`.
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
⬅️ Back: [`01-vectors.md`](01-vectors.md) · ➡️ Next: [`03-elimination-lu.md`](03-elimination-lu.md)
