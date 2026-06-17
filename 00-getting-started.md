# Step 0 — Getting Started 🚀

> Goal: set up your tools and learn **how** to study, before any real math.

**Estimated time:** 2–3 hours · **Difficulty:** ⭐☆☆☆☆

---

## 🎯 What you will be able to do
- Run Python and NumPy on your computer.
- Open and use a Jupyter notebook.
- Know the simple math words used in this course.
- Have a clear daily/weekly study habit.

---

## 1. Install your tools 💻
⏱️ *Time needed: ~45 min*

We use **Python + NumPy**. It is free and used everywhere in data science and AI.

- [ ] Check Python is installed. In a terminal, run:
  ```bash
  python3 --version
  ```
  You should see something like `Python 3.12`.
- [ ] Install the libraries we will use:
  ```bash
  pip3 install numpy matplotlib scipy sympy jupyter
  ```
- [ ] Start a notebook (a nice place to write and run code):
  ```bash
  jupyter notebook
  ```
- [ ] In the notebook, run this to confirm NumPy works:
  ```python
  import numpy as np
  A = np.array([[1, 2], [3, 4]])
  print(A)
  print("shape:", A.shape)
  ```

> **Word help:** a *library* (or *package*) is ready-made code other people wrote
> so you don't have to. `numpy` is the library for numbers and matrices.

---

## 2. NumPy survival kit 🧰
⏱️ *Time needed: ~45 min*

You will reuse these all course. Try each one now.

- [ ] Make a vector and a matrix:
  ```python
  v = np.array([1, 2, 3])           # a vector (1D)
  A = np.array([[1, 2], [3, 4]])    # a matrix (2D)
  ```
- [ ] Basic operations:
  ```python
  A + A          # add
  3 * A          # scale
  A @ v[:2]      # matrix times vector  (@ means matrix multiply)
  A.T            # transpose (flip rows/columns)
  ```
- [ ] Useful builders:
  ```python
  np.zeros((2,3)); np.ones((2,2)); np.eye(3)        # identity matrix
  np.arange(0,10); np.linspace(0,1,5)
  np.random.rand(3,3)
  ```
- [ ] Linear algebra functions (we will learn what these mean later):
  ```python
  np.linalg.solve(A, np.array([1,1]))   # solve A x = b
  np.linalg.inv(A)                      # inverse
  np.linalg.det(A)                      # determinant
  np.linalg.eig(A)                      # eigenvalues
  ```

> ⚠️ Tip: `*` does **element-by-element** multiply. `@` does **matrix** multiply.
> Mixing these up is the #1 beginner bug. Remember: **`@` = real matrix multiply.**

### 📚 Extra resources for this step
*(Each item says exactly what to open.)*
- 💻 **NumPy docs — the "Linear algebra (`numpy.linalg`)" reference page** (bookmark it; you'll return all course) → https://numpy.org/doc/stable/reference/routines.linalg.html
- 💻 **Scientific Python Lectures — §1.4 "NumPy: creating and manipulating numerical data"** and **§1.5 "Matplotlib: plotting"** → https://lectures.scientific-python.org/
- 💻 **VMLS Python Companion (Boyd) — run the "Vectors" notebook (ch 1–5) and the "Matrices" notebook (ch 6–11)** cell by cell → https://web.stanford.edu/~boyd/vmls/
- 🎓 **UT Austin LAFF (edX) — the "Week 1: Vectors in Linear Algebra" setup unit** (installs Python + first exercises) → search *"LAFF edX"*
- 🎥 **Dr. Trefor Bazett — "Linear Algebra" playlist, start at video 1** (use as your weekly companion) → https://www.youtube.com/@DrTreforBazett

---

## 3. Refresh the basic math 🧮
⏱️ *Time needed: ~30 min (more if a topic feels new)*

You do **not** need advanced math. Just be comfortable with these. Tick if OK,
or watch a quick video if not (add the link in *My resources*).

- [ ] Add, subtract, multiply, divide negative numbers (e.g. `-3 * 2 = -6`).
- [ ] Fractions (e.g. `1/2 + 1/3 = 5/6`).
- [ ] Solve a simple equation: if `2x + 4 = 10`, then `x = 3`.
- [ ] What `x` and `y` mean on a graph (the coordinate plane).
- [ ] Basic idea of a function `f(x)`.

> If any feel hard, that is fine. Search "Khan Academy + the topic" and add it below.

---

## 4. How to study (very important) 🧠
⏱️ *Time needed: ~15 min to read now (then use it all course)*

This course is famous but **hard if you only watch videos**. Do this loop every step:

1. **Watch** the MIT lecture once (do not pause to understand everything).
2. **Read** the matching textbook pages slowly.
3. **Re-watch** the hard parts.
4. **Do the homework by hand** — this is where learning really happens.
5. **Code it** in NumPy to check your hand answers.
6. **Explain it out loud** in your own words (even to yourself). If you can teach
   it simply, you understand it.

- [ ] I read these 6 steps and I will follow them.

> **Rule:** never skip step 4 and 5. Watching feels like learning but is not.

---

## 5. ✍️ Homework (do this now)
⏱️ *Time needed: ~20 min*
- [ ] Open a notebook called `my-linear-algebra.ipynb`. You will keep all your work here.
- [ ] In it, recreate every code box from section 2 above and run it.
- [ ] Write one sentence (in English) explaining the difference between `*` and `@`.

## 6. 🧪 Practice
⏱️ *Time needed: ~20 min*
- [ ] Make a 3×3 matrix of your choice and print its transpose.
- [ ] Make two vectors of length 3 and compute their dot product with `np.dot`.
- [ ] Predict the answer of `np.array([1,2]) * np.array([3,4])` **before** running it,
      then run it and check.

---

## ✅ Can I do this? (self-check)
- [ ] I can start Python/Jupyter and import NumPy.
- [ ] I can build a matrix and a vector.
- [ ] I know `@` vs `*`.
- [ ] I have a study habit and a notebook to keep my work.

---

## 📌 My resources (add your own)
> Paste links to videos/articles/tools that helped you. Keep the best ones.

| Link | What it helped with | Rating |
|---|---|---|
|  |  |  |
|  |  |  |

---

## 🗒️ My notes
<!-- Write anything you want to remember here. -->


---
➡️ Next: [`01-vectors.md`](01-vectors.md)
