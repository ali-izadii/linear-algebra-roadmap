# Step 11 — Eigenvalues and Eigenvectors 🧲

> Goal: understand the **eigenvector** — a special vector whose direction does not
> change when a matrix acts on it — and its **eigenvalue**, the stretch factor.

**Estimated time:** 6–8 hours · **Difficulty:** ⭐⭐⭐⭐☆
**You need first:** [`10-determinants.md`](10-determinants.md)

---

## 🎯 What you will be able to do
- Say what an **eigenvector** and an **eigenvalue** are.
- Read the key equation `Ax = λx`.
- Find eigenvalues by solving `det(A − λI) = 0`.
- Find each eigenvector from the nullspace of `A − λI`.
- Use the **trace** and **determinant** to check your answer.
- Do all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Eigenvector** | A special vector `x` whose **direction** stays the same after `A` acts. |
| **Eigenvalue (λ)** | The number that says how much `A` **stretches** that eigenvector. |
| **λ (lambda)** | The Greek letter we use for an eigenvalue. |
| **Characteristic equation** | The equation `det(A − λI) = 0` that gives the eigenvalues. |
| **Trace** | The sum of the diagonal numbers of `A`. |
| **Eigenpair** | One eigenvalue together with its eigenvector. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~2.5 hours*
- [ ] Watch **MIT 18.06 Lecture 21 — "Eigenvalues and eigenvectors"**
      (OCW / YouTube). Focus on `Ax = λx` and `det(A − λI) = 0`.
- [ ] Watch **3Blue1Brown — "Eigenvectors and eigenvalues"** (the best picture
      of what "direction does not change" really means).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 6.1 and 6.2**.

> 🌟 Big idea: **most vectors turn when `A` acts on them, but eigenvectors do
> not.** They only get longer or shorter. The amount is `λ`. Finding these
> special directions makes hard matrix problems simple.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- ⭐🆓 **Setosa — "Eigenvectors and Eigenvalues, explained visually" (drag the vectors)** → https://setosa.io/ev/eigenvectors-and-eigenvalues/
- 🆓 **3Blue1Brown — Ch 14 "Eigenvectors and eigenvalues"** and **Ch 15 "A quick trick for computing eigenvalues"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **MML book — §4.2 "Eigenvalues and eigenvectors"** → https://mml-book.github.io/
- 🆓 **Immersive Linear Algebra — Chapter 10 "Eigenvalues and Eigenvectors"** → http://immersivemath.com/ila/
- ⭐🎥 **Steve Brunton — "Eigenvalues and Eigenvectors" video** → https://www.youtube.com/@Eigensteve
- 🎥 **Dr. Trefor Bazett — "Eigenvalues and Eigenvectors: the basics" + "Finding Eigenvalues and Eigenvectors"** → https://www.youtube.com/@DrTreforBazett

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**An eigenvector** of `A` is a special vector `x` (not the zero vector). When `A`
acts on it, the **direction does not change** — `A` only stretches or shrinks it:
```
A x = λ x
```
The number `λ` (lambda) is the **eigenvalue**. It is the **stretch factor**.
- `λ = 2` → the eigenvector gets **twice as long**, same direction.
- `λ = 1` → it does not change at all.
- `λ = −1` → it flips to the opposite direction, same length.
- `λ = 0` → it gets squashed to zero (so `x` is in the nullspace).

**How to find them** (two steps):
1. **Eigenvalues:** solve the **characteristic equation**
   ```
   det(A − λI) = 0
   ```
   `I` is the identity matrix. This gives a polynomial in `λ`; its roots are the
   eigenvalues.
2. **Eigenvectors:** for each `λ`, solve `(A − λI) x = 0`. The solutions are the
   eigenvectors. They live in the **nullspace** of `A − λI`.

**Two easy checks** (use these every time):
- **Sum** of all eigenvalues = the **trace** (sum of the diagonal of `A`).
- **Product** of all eigenvalues = `det(A)`.

**Worked 2×2 example.** Let
```
A = [2  1]
    [1  2]
```
Step 1: `A − λI = [[2−λ, 1],[1, 2−λ]]`. Its determinant is
`(2−λ)(2−λ) − 1·1 = (2−λ)² − 1`.
Set it to `0`: `(2−λ)² = 1`, so `2−λ = ±1`, giving `λ = 1` and `λ = 3`.
Check: sum `1 + 3 = 4 = trace`. Product `1·3 = 3 = det`. ✅
Step 2:
- For `λ = 3`: `(A − 3I)x = [[−1,1],[1,−1]]x = 0` → `x = [1, 1]`.
- For `λ = 1`: `(A − 1I)x = [[1,1],[1,1]]x = 0` → `x = [1, −1]`.

So `A` stretches `[1,1]` by `3` and `[1,−1]` by `1`. Those are its special
directions.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~1.5 hours*
Do these in your notebook.
- [ ] Find eigenvalues and eigenvectors with NumPy:
  ```python
  import numpy as np
  A = np.array([[2,1],[1,2]])
  vals, vecs = np.linalg.eig(A)
  print(vals)         # the eigenvalues λ
  print(vecs)         # eigenvectors are the COLUMNS
  ```
- [ ] Verify `A @ v ≈ λ v` for each eigenpair:
  ```python
  for i in range(len(vals)):
      v = vecs[:, i]
      print(np.allclose(A @ v, vals[i] * v))   # True
  ```
- [ ] Check the trace and determinant relations:
  ```python
  print(sum(vals), np.trace(A))            # ≈ equal
  print(np.prod(vals), np.linalg.det(A))   # ≈ equal
  ```
- [ ] Pick a 2×2 by hand (e.g. `[[2,1],[1,2]]`), find its eigenvalues by hand,
      then confirm with `np.linalg.eig`.

> Note: NumPy returns eigenvectors with **length 1**, so they may look different
> from your hand answer (e.g. `[0.707, 0.707]` instead of `[1, 1]`). The
> **direction** is the same — that is what matters.

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] By hand, find the eigenvalues and eigenvectors of `[[2,1],[1,2]]`.
- [ ] By hand, do the same for `[[3,0],[0,5]]` (a diagonal matrix — easy!).
- [ ] For each, verify that the eigenvalues **sum** to the trace and **multiply**
      to the determinant.
- [ ] Explain in your own words, in 2–3 sentences, what an eigenvector is.
- [ ] **From the MIT psets:** do Strang Section **6.1** and **6.2** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `check_eigen(A, lam, v)` that returns `True` if `A @ v ≈ lam * v`.
- [ ] Generate a random 2×2 matrix, get its eigenpairs, and confirm each one
      with your `check_eigen`.
- [ ] Write code that prints the sum and product of the eigenvalues and compares
      them to the trace and determinant.
- [ ] Take `[[2,1],[1,2]]`, draw each eigenvector and its image `A @ v` with
      Matplotlib. Confirm the arrows point the **same way** (only the length changes).

---

## ✅ Can I do this? (self-check)
- [ ] I can explain `Ax = λx` in words.
- [ ] I can find eigenvalues from `det(A − λI) = 0`.
- [ ] I can find an eigenvector from the nullspace of `A − λI`.
- [ ] I know that the eigenvalues sum to the trace and multiply to the determinant.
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
⬅️ Back: [`10-determinants.md`](10-determinants.md) · ➡️ Next: [`12-diagonalization.md`](12-diagonalization.md)
