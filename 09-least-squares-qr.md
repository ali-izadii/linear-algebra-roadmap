# Step 9 — Least Squares, Gram–Schmidt, and QR 📊

> Goal: fit the **best line** to data that does not lie perfectly straight, and
> learn **orthonormal** vectors, **Gram–Schmidt**, and the **QR** factorization.

**Estimated time:** 8–10 hours · **Difficulty:** ⭐⭐⭐⭐☆
**You need first:** [`08-projections.md`](08-projections.md)

---

## 🎯 What you will be able to do
- Explain **least squares**: the best fit when data does not lie exactly on a line.
- Solve the **normal equations** `AᵀA x̂ = Aᵀb` to find the best answer `x̂`.
- Say what **orthonormal** vectors and an **orthogonal matrix** `Q` are.
- Use **Gram–Schmidt** to turn vectors into orthonormal ones.
- Use the **QR factorization** `A = QR` and say why it helps.
- Fit a line to noisy data in NumPy and plot it.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Least squares** | The best fit that makes the **total squared error** as small as possible. |
| **Normal equations** | The equations `AᵀA x̂ = Aᵀb` that give the best `x̂`. |
| **Orthonormal** | Vectors that are perpendicular **and** each has length 1. |
| **Orthogonal matrix `Q`** | A matrix with orthonormal columns: `QᵀQ = I`. |
| **Gram–Schmidt** | A recipe to turn any independent vectors into orthonormal ones. |
| **QR factorization** | Split `A = QR`: `Q` orthonormal columns, `R` upper triangular. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~3 hours*
- [ ] Watch **MIT 18.06 Lecture 16 — "Projection matrices and least squares"**
      (OCW / YouTube).
- [ ] Watch **MIT 18.06 Lecture 17 — "Orthogonal matrices and Gram-Schmidt"**.
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 4.3 and 4.4**
      (least squares, and orthogonal bases / Gram–Schmidt).

> 🌟 Big idea: **least squares is the most used tool in real data science.**
> Almost every "fit a model to data" task starts here. Learn it well.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- ⭐🆓 **VMLS (Boyd) — Ch 12 "Least squares" + Ch 13 "Least squares data fitting"; §5.4 "Gram-Schmidt algorithm" and §10.4 "QR factorization"** → https://web.stanford.edu/~boyd/vmls/
- 🆓 **MML book — §3.5 "Orthonormal basis" + §3.8 "Orthogonal projections" (the least-squares link)** → https://mml-book.github.io/
- 💻 **NumPy docs — `numpy.linalg.lstsq` and `numpy.linalg.qr` reference pages** → https://numpy.org/doc/stable/reference/routines.linalg.html
- ⭐🎥 **Steve Brunton — the "Least-Squares Regression" videos (mathematical overview + examples)** → https://www.youtube.com/@Eigensteve
- 🎓 **Stanford EE263 — Lecture 4 "QR factorization" + Lecture 5 "Least-squares" + Lecture 6 "Least-squares applications", notes sets 4–6** → https://ee263.stanford.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~1 hour*

**Least squares.** You have data points that do **not** sit on one straight line.
You still want the **best** line. "Best" means the line that makes the **total
squared error** (the up-and-down gaps, squared and added) as small as possible.

**How to find it: the normal equations.** Write the problem as `Ax = b`. It has
no exact solution, so we project `b` onto the column space (Step 8). The best
`x̂` solves:

```
AᵀA x̂ = Aᵀb
```

This `x̂` gives the smallest total squared error. That is the whole idea.

**Orthonormal vectors.** These are perpendicular **and** each has length 1.
They are the nicest vectors to work with.

**Orthogonal matrix `Q`.** Its columns are orthonormal, so `QᵀQ = I`. This makes
math simple: with orthonormal columns there is no `(AᵀA)⁻¹` to fight with,
because `QᵀQ = I` already.

**Gram–Schmidt.** A step-by-step recipe. You feed it independent vectors, and it
gives back orthonormal vectors that span the same space. The trick: from each
new vector, **subtract its projections** onto the ones you already made, then
**normalize** (divide by its length).

**QR factorization.** Gram–Schmidt on the columns of `A` gives `A = QR`:
- `Q` has orthonormal columns.
- `R` is upper triangular (zeros below the diagonal).

With `A = QR`, least squares becomes easy and **numerically stable**:
`R x̂ = Qᵀb`. This is what real software uses.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~2 hours*
Do these in your notebook.
- [ ] **Fit a line to noisy data** two ways and compare:
  ```python
  import numpy as np
  x = np.array([0,1,2,3,4])
  b = np.array([1.0, 0.9, 2.1, 2.9, 4.2])   # noisy y-values
  A = np.column_stack([np.ones_like(x), x])  # columns: [1, x]

  # Way 1: np.linalg.lstsq
  xhat1, *_ = np.linalg.lstsq(A, b, rcond=None)

  # Way 2: solve the normal equations directly
  xhat2 = np.linalg.solve(A.T @ A, A.T @ b)

  print(xhat1, xhat2)        # should match
  ```
- [ ] **Plot the data and the fitted line** with matplotlib:
  ```python
  import matplotlib.pyplot as plt
  plt.scatter(x, b, color='r')                 # the data points
  plt.plot(x, A @ xhat2, color='b')            # the best-fit line
  plt.grid(); plt.show()
  ```
- [ ] **QR factorization** and checks:
  ```python
  Q, R = np.linalg.qr(A)
  print(np.allclose(Q.T @ Q, np.eye(Q.shape[1])))   # QᵀQ = I  → True
  print(np.allclose(Q @ R, A))                       # QR = A   → True
  ```
- [ ] **(Optional) Gram–Schmidt by hand** on 2 vectors:
  ```python
  a1 = np.array([1.0, 1.0, 0.0])
  a2 = np.array([1.0, 0.0, 1.0])
  q1 = a1 / np.linalg.norm(a1)
  v2 = a2 - (a2 @ q1) * q1          # subtract the projection
  q2 = v2 / np.linalg.norm(v2)
  print(q1 @ q2)                    # ~0  → orthogonal
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~2 hours*
Do these on paper first, then check with code.
- [ ] Fit a line through 3 given points using the normal equations.
      Set up `A` (columns `[1, x]`) and `b`, compute `AᵀA` and `Aᵀb`,
      then solve `AᵀA x̂ = Aᵀb`.
- [ ] Do **Gram–Schmidt** on two simple vectors by hand, e.g. `a1 = [1,1]`
      and `a2 = [2,0]`. Find `q1`, then `q2`. Check `q1ᵀq2 = 0`.
- [ ] Explain in one sentence what "least squares" minimizes.
- [ ] Write down what `QᵀQ = I` tells you about the columns of `Q`.
- [ ] **From the MIT psets:** do Strang Section **4.3** and **4.4** problems.
      Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~1 hour*
- [ ] Write `fit_line(x, y)` that builds `A`, solves the normal equations, and
      returns the slope and intercept.
- [ ] Compare your `fit_line` answer to `np.linalg.lstsq` on the same data.
- [ ] Write `gram_schmidt(vectors)` for a list of vectors and check the output
      columns satisfy `QᵀQ ≈ I`.
- [ ] Generate noisy points around a known line, fit it, and check your slope is
      close to the true slope.

---

## ✅ Can I do this? (self-check)
- [ ] I can explain least squares as the smallest total squared error.
- [ ] I can set up and solve the normal equations `AᵀA x̂ = Aᵀb`.
- [ ] I know what orthonormal vectors and an orthogonal matrix `Q` are.
- [ ] I can describe what Gram–Schmidt does.
- [ ] I can run `np.linalg.qr` and check `QᵀQ = I` and `QR = A`.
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
⬅️ Back: [`08-projections.md`](08-projections.md) · ➡️ Next: [`10-determinants.md`](10-determinants.md)
