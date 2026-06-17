# Step 8 — Orthogonality and Projections 📐

> Goal: understand when vectors are **perpendicular**, and how to find the
> **closest point** in a subspace to a vector `b` (this is called a **projection**).

**Estimated time:** 7–9 hours · **Difficulty:** ⭐⭐⭐⭐☆
**You need first:** [`07-four-subspaces.md`](07-four-subspaces.md)

---

## 🎯 What you will be able to do
- Say when two vectors or two subspaces are **orthogonal** (perpendicular).
- Project a vector `b` onto a **line** and find the closest point `p`.
- Build the **projection matrix** `P` onto the column space of a matrix `A`.
- Show that the **error** `e = b − p` is perpendicular to the subspace.
- Explain **why** we project: to get close when `Ax = b` has no exact answer.
- Do all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Orthogonal** | A fancy word for **perpendicular** (90° apart). |
| **Dot product = 0** | The test for orthogonal: `aᵀb = 0` means they are perpendicular. |
| **Projection** | The shadow of `b` onto a line or subspace — the **closest point** in it. |
| **Projection matrix `P`** | A matrix that does the projecting: `p = Pb`. |
| **Error `e`** | What is left over: `e = b − p`. It is perpendicular to the subspace. |
| **Column space** | All linear combinations of the columns of `A` (the subspace we project onto). |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~3 hours*
- [ ] Watch **MIT 18.06 Lecture 14 — "Orthogonal vectors and subspaces"**
      (OCW / YouTube).
- [ ] Watch **MIT 18.06 Lecture 15 — "Projections onto subspaces"**.
- [ ] Watch **3Blue1Brown — "Dot products and duality"** (good pictures for
      what the dot product really means).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 4.1 and 4.2**
      (orthogonality, and projections).

> 🌟 Big idea: when `Ax = b` has **no solution**, we cannot hit `b`. So we find
> the **closest** point we *can* reach inside the column space. That closest
> point is the **projection** `p`. This idea leads straight to **least squares**.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **3Blue1Brown — Ch 9 "Dot products and duality"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **MML book — §3.4 "Angles and orthogonality" + §3.8 "Orthogonal projections"** → https://mml-book.github.io/
- 🆓 **Khan Academy — "Alternate coordinate systems (bases)" → "Orthogonal projections"** → https://www.khanacademy.org/math/linear-algebra
- 🆓 **Immersive Linear Algebra — Chapter 3 "The Dot Product" (orthogonality part)** → http://immersivemath.com/ila/
- 🎥 **Dr. Trefor Bazett — "Projections onto Subspaces" + "The Projection Matrix"** videos → https://www.youtube.com/@DrTreforBazett
- 🎓 **Stanford EE263 — Lecture 4 "Orthonormal sets of vectors and QR factorization" (projection part), notes set 4** → https://ee263.stanford.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 minutes*

**Orthogonal = perpendicular.** Two vectors `a` and `b` are orthogonal when
their dot product is zero: `aᵀb = 0`. (Remember this test!)

**Orthogonal subspaces.** Two subspaces are orthogonal when **every** vector in
one is perpendicular to **every** vector in the other.

**Projecting onto a line.** Take a line through the vector `a`. We want the point
`p` on that line that is closest to `b`. The answer:

```
p = (aᵀb / aᵀa) · a
```

The number `aᵀb / aᵀa` tells you how far along `a` to go.

**The error is perpendicular.** The leftover `e = b − p` is perpendicular to the
line: `aᵀe = 0`. That is *why* `p` is the closest point.

**Projecting onto a whole subspace** (the column space of `A`):

```
P = A (AᵀA)⁻¹ Aᵀ      and      p = P b
```

`P` is the **projection matrix**. It turns any `b` into its closest point in the
column space.

**The error rule again:** `e = b − p` is perpendicular to the column space, so
`Aᵀe = 0`.

**Two nice properties of `P`:**
- `P² = P` → projecting twice is the same as once (you are already there).
- `Pᵀ = P` → `P` is symmetric.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~2 hours*
Do these in your notebook.
- [ ] **Project onto a line** and check the error is perpendicular:
  ```python
  import numpy as np
  a = np.array([1,2,2]); b = np.array([1,1,1])
  p = (a @ b) / (a @ a) * a      # projection of b onto the line through a
  e = b - p                       # the error
  print(p)
  print(a @ e)                    # should be ~0  (perpendicular!)
  ```
- [ ] **Build the projection matrix** for a tall matrix `A`:
  ```python
  A = np.array([[1,0],[1,1],[1,2]])      # 3 rows, 2 columns (tall)
  P = A @ np.linalg.inv(A.T @ A) @ A.T
  print(np.round(P, 3))
  ```
- [ ] **Check the properties** of `P`:
  ```python
  print(np.allclose(P @ P, P))    # P² = P  → True
  print(np.allclose(P.T, P))      # Pᵀ = P  → True
  ```
- [ ] **Show `p` is closest.** Project some `b`, then compare distances:
  ```python
  b = np.array([6,0,0])
  p = P @ b
  print(np.linalg.norm(b - p))             # distance to the projection
  print(np.linalg.norm(b - A @ [1,1]))     # distance to another point in col space
  ```
  The projection `p` should be the **smaller** distance.

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] Project `b = [1,1,1]` onto the line through `a = [1,2,2]`.
      Find the number `aᵀb / aᵀa`, then the point `p`.
- [ ] Compute the projection **matrix** onto that same line by hand:
      `P = (a aᵀ) / (aᵀa)`.
- [ ] Show that the error `e = b − p` satisfies `aᵀe = 0` (so `e ⟂ a`).
- [ ] Explain in one sentence why we project when `Ax = b` has no solution.
- [ ] **From the MIT psets:** do Strang Section **4.1** and **4.2** problems.
      Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 minutes*
- [ ] Write a function `project_on_line(a, b)` that returns `p`. Test that
      `a @ (b - p)` is `~0`.
- [ ] Write `projection_matrix(A)` that returns `P = A (AᵀA)⁻¹ Aᵀ`.
- [ ] Write a check `is_projection(P)` that returns `True` when `P² ≈ P`
      **and** `Pᵀ ≈ P`.
- [ ] Pick a random `b`, project it, and confirm the error `e = b − p` gives
      `A.T @ e ≈ 0`.

---

## ✅ Can I do this? (self-check)
- [ ] I can test if two vectors are orthogonal using the dot product.
- [ ] I can project `b` onto a line and find the closest point `p`.
- [ ] I can build the projection matrix `P` onto a column space.
- [ ] I know `P² = P` and `Pᵀ = P`, and what they mean.
- [ ] I can explain why the error `e` is perpendicular to the subspace.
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
⬅️ Back: [`07-four-subspaces.md`](07-four-subspaces.md) · ➡️ Next: [`09-least-squares-qr.md`](09-least-squares-qr.md)
