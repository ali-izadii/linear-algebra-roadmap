# Step 12 — Diagonalization and Applications 🔢

> Goal: learn to **diagonalize** a matrix as `A = S Λ S⁻¹`, use it to take **powers**
> of `A` fast, and meet three big applications: **Markov** matrices, **differential
> equations**, and the **matrix exponential**.

**Estimated time:** 7–9 hours · **Difficulty:** ⭐⭐⭐⭐☆
**You need first:** [`11-eigenvalues.md`](11-eigenvalues.md)

---

## 🎯 What you will be able to do
- Write a matrix as `A = S Λ S⁻¹` using its eigenvectors and eigenvalues.
- Say **when** this is possible (enough independent eigenvectors).
- Compute `Aᵏ` the easy way: `Aᵏ = S Λᵏ S⁻¹`.
- Find the **steady state** of a Markov matrix.
- Solve `du/dt = Au` with eigenvalues, and use `e^(At)`.
- Do all of this in NumPy / SciPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Diagonalize** | Rewrite `A` as `S Λ S⁻¹`, using eigenvectors and eigenvalues. |
| **Λ (capital lambda)** | A diagonal matrix. Its diagonal holds the eigenvalues. |
| **S** | A matrix whose **columns are the eigenvectors** of `A`. |
| **Power `Aᵏ`** | `A` multiplied by itself `k` times. |
| **Markov matrix** | A matrix of probabilities. Each column adds up to `1`. |
| **Steady state** | The vector that stops changing when you keep multiplying by `A`. |
| **Matrix exponential** | `e^(At)`. Solves `du/dt = Au`, like `e^x` solves `dy/dt = ay`. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~3 hours*
- [ ] Watch **MIT 18.06 Lecture 22 — "Diagonalization and powers of A"**
      (OCW / YouTube). This is the core idea.
- [ ] Watch **MIT 18.06 Lecture 23 — "Differential equations and exp(At)"**.
- [ ] Watch **MIT 18.06 Lecture 24 — "Markov matrices; Fourier series"**
      (focus on the Markov part).
- [ ] Read Strang, **Sections 6.2 and 6.3**, and **Section 10.3** (Markov matrices).

> 🌟 Big idea: **eigenvectors are the "natural directions" of `A`.**
> In those directions `A` only stretches (by `λ`). So a hard matrix job becomes
> an easy number job: just work with the eigenvalues.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- ⭐🆓 **Setosa — "Markov Chains, explained visually"** → https://setosa.io/ev/markov-chains/
- 🆓 **3Blue1Brown — Ch 14 "Eigenvectors and eigenvalues" (diagonalization view) + Ch 13 "Change of basis"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **MML book — §4.4 "Eigendecomposition and diagonalization"** → https://mml-book.github.io/
- 💻 **SciPy docs — `scipy.linalg.expm` (matrix exponential) reference** → https://docs.scipy.org/doc/scipy/reference/linalg.html
- 🎥 **Steve Brunton — "Linear Systems of ODEs" / matrix-exponential videos** → https://www.youtube.com/@Eigensteve
- ⭐🎓 **Stanford EE263 — Lecture 9 "Autonomous linear dynamical systems", Lecture 10 "Solution via Laplace transform & matrix exponential", Lecture 11 "Eigenvectors and diagonalization", notes sets 9–11** → https://ee263.stanford.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**Diagonalization.** Put the eigenvectors of `A` as the **columns** of a matrix `S`.
Put the eigenvalues on the diagonal of `Λ`. Then:

```
A = S Λ S⁻¹
```

This works **only if `A` has enough independent eigenvectors** (for an `n×n`
matrix, you need `n` of them). Then `S` has an inverse and the formula holds.

**Why it is powerful — powers become easy.** Watch what happens to `A²`:

```
A² = (S Λ S⁻¹)(S Λ S⁻¹) = S Λ (S⁻¹S) Λ S⁻¹ = S Λ² S⁻¹
```

The middle `S⁻¹S` cancels to `I`. The same trick repeats, so:

```
Aᵏ = S Λᵏ S⁻¹
```

And `Λᵏ` is easy: just raise each eigenvalue to the power `k`. No big matrix
multiplications needed.

**Application 1 — Markov matrices.** A Markov matrix has columns that are
probabilities (each column adds to `1`, no negative numbers). Two facts:
- Its **biggest eigenvalue is always `1`**.
- The **steady state** is the eigenvector for `λ = 1` (scaled so it adds to `1`).

If you start with any state vector and multiply by `A` again and again, you drift
toward this steady state. This is the math behind Google's **PageRank**.

*Tiny example.* Let

```
A = [[0.9, 0.2],
     [0.1, 0.8]]
```

Each column adds to `1`. The steady state `x` solves `Ax = x`. Here
`x = [2/3, 1/3]`. Check: `0.9·(2/3) + 0.2·(1/3) = 0.6 + 0.0667 = 2/3`. ✅
So in the long run, 2/3 of things end up in state 1.

**Application 2 — differential equations.** To solve `du/dt = Au`, use the
eigenvalues `λ_i` and eigenvectors `x_i`:

```
u(t) = c₁ e^(λ₁t) x₁ + c₂ e^(λ₂t) x₂ + ...
```

The `c_i` come from the starting vector `u(0)`. Each eigenvalue controls **growth
or decay**: `λ < 0` shrinks, `λ > 0` grows.

**Application 3 — the matrix exponential `e^(At)`.** This packs the whole solution
into one object: `u(t) = e^(At) u(0)`. It is defined like the normal `e^x` series,
and if `A = S Λ S⁻¹` then `e^(At) = S e^(Λt) S⁻¹`.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~2 hours*
Do these in your notebook.
- [ ] **Diagonalize and rebuild** a small matrix:
  ```python
  import numpy as np
  A = np.array([[2.0, 1.0],
                [1.0, 2.0]])
  vals, S = np.linalg.eig(A)        # vals = eigenvalues, S columns = eigenvectors
  Lam = np.diag(vals)
  A_rebuilt = S @ Lam @ np.linalg.inv(S)
  print(np.allclose(A, A_rebuilt))  # should be True
  ```
- [ ] **Power, two ways**, and compare:
  ```python
  k = 5
  direct = np.linalg.matrix_power(A, k)
  via_eig = S @ np.diag(vals**k) @ np.linalg.inv(S)
  print(np.allclose(direct, via_eig))   # should be True
  ```
- [ ] **Markov steady state** with the `λ = 1` eigenvector:
  ```python
  M = np.array([[0.9, 0.2],
                [0.1, 0.8]])
  vals, vecs = np.linalg.eig(M)
  i = np.argmin(np.abs(vals - 1))   # find the eigenvalue closest to 1
  steady = vecs[:, i]
  steady = steady / steady.sum()    # make it add to 1
  print(steady)                     # ~ [0.667, 0.333]
  ```
- [ ] **Steady state by repeated multiplying** (should match above):
  ```python
  x = np.array([1.0, 0.0])
  for _ in range(100):
      x = M @ x
  print(x)                          # ~ [0.667, 0.333]
  ```
- [ ] **Matrix exponential** with SciPy:
  ```python
  from scipy.linalg import expm
  print(expm(A * 0.0))   # e^(A·0) = identity I
  print(expm(A))         # the matrix exponential e^A
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] Diagonalize a `2×2` matrix by hand: find its eigenvalues and eigenvectors,
      write `S`, `Λ`, and `S⁻¹`.
- [ ] Use that diagonalization to compute `A⁵` (use `Aᵏ = S Λᵏ S⁻¹`).
- [ ] For the Markov matrix `[[0.7, 0.4], [0.3, 0.6]]`, find the **steady state**
      by hand (solve `Ax = x` with the entries adding to `1`).
- [ ] Explain in one sentence why the steady state belongs to `λ = 1`.
- [ ] **From the MIT psets:** do Strang Section **6.2** and **6.3** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `diagonalize(A)` that returns `S, Lam` and a `bool` telling whether
      the rebuild `S @ Lam @ inv(S)` matches `A`.
- [ ] Write `is_markov(A)` that checks every column adds to `1` and has no
      negative entries.
- [ ] Write `steady_state(M)` two ways (eigenvector and repeated multiply) and
      confirm they agree.
- [ ] Solve `du/dt = Au` for a `2×2` `A` and a starting `u(0)`. Plot each
      component of `u(t)` over time and see which grows or decays.

---

## ✅ Can I do this? (self-check)
- [ ] I can write `A = S Λ S⁻¹` and say what `S` and `Λ` are.
- [ ] I know when a matrix **cannot** be diagonalized.
- [ ] I can compute `Aᵏ` using the eigenvalues.
- [ ] I can find a Markov matrix's steady state two ways.
- [ ] I can explain how eigenvalues solve `du/dt = Au`.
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
⬅️ Back: [`11-eigenvalues.md`](11-eigenvalues.md) · ➡️ Next: [`13-symmetric-positive-definite.md`](13-symmetric-positive-definite.md)
