# Step 15 — Applications + Capstone: PCA, Image Compression, and Numerics 🚀

> Goal: connect **everything** to the real world — **PCA**, **image
> compression**, the **pseudoinverse**, and **numerical stability**.

**Estimated time:** 10–14 hours · **Difficulty:** ⭐⭐⭐⭐⭐
**You need first:** [`14-svd.md`](14-svd.md)

---

## 🎯 What you will be able to do
- Do **PCA** (Principal Component Analysis) with the SVD.
- **Compress an image** by keeping only the top-`k` SVD pieces.
- Use the **pseudoinverse** `A⁺` to solve least-squares problems.
- Read a **condition number** and say if a solution is **trustworthy**.
- Think like a professional: care about **stability**, not just the formula.
- Finish a **capstone project** that proves your skills.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **PCA** | A way to find the most important directions in data and reduce dimensions. |
| **Variance** | How spread out the data is. PCA keeps the directions of biggest spread. |
| **Center the data** | Subtract the mean so the data sits around `0`. |
| **Covariance matrix** | A matrix showing how features change together. |
| **Pseudoinverse `A⁺`** | The best "inverse" for non-square or singular matrices. |
| **Least-squares** | The best-fit answer when there is no exact solution. |
| **Floating point** | How computers store decimals — with tiny rounding errors. |
| **Condition number** | `σ_max / σ_min`. High = unstable / not trustworthy. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~4h*
- [ ] Watch the **MIT 18.06 spring 2019 applications**: PCA / statistics and
      **principal components**, **image compression**, and the **pseudoinverse**.
- [ ] Watch **MIT OCW 18.06 Lecture 33 — "Left and right inverses;
      pseudoinverse"** (OCW / YouTube).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 7.3 and 7.4**,
      and **Chapter 12 (data)**.
- [ ] Read about **numerical linear algebra**: **floating point error** and the
      **condition number**.

> 🌟 Big idea: A real formula and a *trustworthy* answer are not the same thing.
> Computers make tiny **rounding errors**. **Professionals always think about
> stability** — they ask "can I trust this number?", not just "is the formula
> right?".

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- ⭐🆓 **Setosa — "Principal Component Analysis, explained visually"** → https://setosa.io/ev/principal-component-analysis/
- 🆓 **Jonathon Shlens — "A Tutorial on Principal Component Analysis" (read §3–§6: the SVD derivation)** → https://arxiv.org/abs/1404.1100
- 🆓 **MML book — Chapter 10 "Dimensionality Reduction with Principal Component Analysis" (the whole chapter)** → https://mml-book.github.io/
- 💻 **scikit-learn — User Guide §2.5 "Decomposing signals in components → PCA" and the `sklearn.decomposition.PCA` API** → https://scikit-learn.org/stable/modules/decomposition.html
- 🎥 **StatQuest — "Principal Component Analysis (PCA), Step-by-Step"** → search on YouTube
- ⭐🎥 **Steve Brunton — "Principal Component Analysis (PCA)" + "SVD: Image Compression / Eigenfaces" videos (SVD playlist)** → https://www.youtube.com/@Eigensteve
- 🎓 **UW — Brunton & Kutz, "Data-Driven Science & Engineering", Ch 1 §1.5 "Principal Component Analysis" + §1.6 "Eigenfaces"** → https://databook.uw.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~1h*

This step **connects everything** you learned to the real world.

### (1) PCA — Principal Component Analysis
Goal: find the few directions that explain the most about your data.
Steps:
1. **Center** the data (subtract the mean of each column).
2. Take the **SVD** of the centered data (or eigenvectors of the **covariance
   matrix** — same idea).
3. The **top directions** (first columns of `V`) are the **principal
   components**. They explain the **most variance** (most spread).

Use it to **reduce dimensions** (e.g. 100 features → 2) and **visualize** data.

### (2) Image compression
An **image is just a matrix** of pixel numbers.
Take its **SVD** and keep only the **top-k** pieces:

```
A ≈ σ₁ u₁v₁ᵀ + ... + σ_k u_kv_kᵀ
```

You store far fewer numbers but the picture still looks almost the same.
This is the SVD low-rank idea from Step 14, used on real images.

### (3) The pseudoinverse `A⁺` (via SVD)
Not every matrix has an inverse (non-square, or singular).
The **pseudoinverse `A⁺`** is the **best-possible "inverse"**.
- It always exists.
- `x = A⁺ b` gives the **least-squares** (best-fit) solution.

You build it from the SVD: flip the nonzero singular values (`1/σ`) and
transpose. NumPy does this for you with `np.linalg.pinv`.

### (4) Numerics — can I trust this answer?
Computers use **floating point**, so they make tiny rounding errors.
The **condition number** measures the danger:

```
condition number = σ_max / σ_min   (biggest ÷ smallest singular value)
```

- **Small** (near 1) → safe, stable, trustworthy.
- **Large** (huge) → unstable, the answer may be **garbage**.

A matrix with a tiny smallest singular value is **near-singular** and
**dangerous** to invert. Always check the condition number on real data.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~3h*
Do these in your notebook.

- [ ] **PCA on the Iris dataset** using the SVD:
  ```python
  import numpy as np
  from sklearn.datasets import load_iris
  import matplotlib.pyplot as plt

  data = load_iris()
  X, y = data.data, data.target
  Xc = X - X.mean(axis=0)            # 1. center the data
  U, S, Vt = np.linalg.svd(Xc, full_matrices=False)
  PC2 = Xc @ Vt[:2].T               # 2. project to top 2 components
  plt.scatter(PC2[:, 0], PC2[:, 1], c=y)   # 3. classes separate nicely
  plt.xlabel("PC1"); plt.ylabel("PC2"); plt.show()
  ```
- [ ] **Compress a grayscale image** at several `k` values:
  ```python
  from numpy import diag
  # img is a 2D grayscale array (rows x cols), values 0..255
  U, S, Vt = np.linalg.svd(img, full_matrices=False)
  for k in [5, 20, 50]:
      approx = U[:, :k] @ diag(S[:k]) @ Vt[:k, :]
      plt.imshow(approx, cmap="gray"); plt.title(f"k={k}"); plt.show()
  ```
- [ ] **Pseudoinverse for least-squares:**
  ```python
  A = np.array([[1, 1], [1, 2], [1, 3]], dtype=float)  # tall, no exact solve
  b = np.array([1, 2, 2], dtype=float)
  x = np.linalg.pinv(A) @ b          # best-fit solution
  print("least-squares x =", x)
  ```
- [ ] **Condition number — danger check:**
  ```python
  good = np.array([[2, 0], [0, 2]], dtype=float)
  bad  = np.array([[1, 1], [1, 1.0001]], dtype=float)  # near-singular
  print("good cond:", np.linalg.cond(good))   # small → safe
  print("bad cond :", np.linalg.cond(bad))    # huge → dangerous
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~2.5h*
Do these on paper first, then check with code.
- [ ] Explain **PCA** in your own words (3–4 sentences). What does "principal
      component" mean?
- [ ] Estimate the **storage saved** by a rank-`k` image approximation.
      Full image stores `m × n` numbers. The rank-`k` SVD stores about
      `k(m + n + 1)` numbers. For `m = n = 512` and `k = 50`, which is smaller,
      and by how much?
- [ ] Explain what a **large condition number** means for trusting a solution.
- [ ] Explain why the **pseudoinverse** gives a least-squares answer.
- [ ] **From the MIT psets:** do Strang Section **7.3** and **7.4** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~1h*
- [ ] Write `pca(X, k)` that centers `X`, runs the SVD, and returns the data
      projected onto `k` components.
- [ ] Write `compress(img, k)` that returns a rank-`k` image. Plot the file-size
      idea: `k(m+n+1)` numbers vs `m*n`.
- [ ] Write `solve_ls(A, b)` using `np.linalg.pinv` and compare it to
      `np.linalg.lstsq`.
- [ ] Make a near-singular matrix yourself and print its condition number.
      Show that solving `Ax = b` gives a wildly different `x` if you change `b`
      by a tiny amount.

---

## ✅ Can I do this? (self-check)
- [ ] I can run **PCA** with the SVD and explain the components.
- [ ] I can **compress an image** with the SVD and say what `k` controls.
- [ ] I can use the **pseudoinverse** for least-squares.
- [ ] I can read a **condition number** and say if an answer is trustworthy.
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

## 🏆 Capstone project (prove you are professional)
This is your final test. Do a **complete, real** project from start to finish.
Take your time. This is the work you can show to others.

- [ ] **(1) Pick a real dataset.** Something you find interesting (a CSV, an
      image, a public dataset). Write down where it came from.
- [ ] **(2) Clean and center it.** Remove bad rows. Subtract the mean so the
      data sits around `0`. Explain why centering matters for PCA.
- [ ] **(3) Run PCA with the SVD.** Project the data to 2D and plot it. In
      plain English, explain **what the top components mean** for your data.
- [ ] **(4) Build a least-squares model** (e.g. fit a line or plane with the
      pseudoinverse). **Evaluate it** — measure the error and say if it is good.
- [ ] **(5) Write a short report.** Explain the **linear algebra you used** in
      plain English: vectors, matrices, SVD, PCA, least-squares, stability.
- [ ] **(6) Share it.** Put it on **GitHub** or a **blog** so others can read it.

🎉 You did it! You went from "I am not strong in math" to building a real
data-science project with linear algebra. Be proud — this is professional work.

- [ ] **I can now read ML / data-science math without getting lost.**

---
⬅️ Back: [`14-svd.md`](14-svd.md) · ➡️ Next: 🎉 **Finished — see the roadmap:** [`README.md`](README.md)
