# Step 5 — The Nullspace and Solving Ax = 0 🕳️

> Goal: find the **nullspace** `N(A)` (all solutions to `Ax = 0`) and use it to
> write the **complete solution** of `Ax = b`.

**Estimated time:** 6–8 hours · **Difficulty:** ⭐⭐⭐☆☆
**You need first:** [`04-vector-spaces.md`](04-vector-spaces.md)

---

## 🎯 What you will be able to do
- Say what the **nullspace** `N(A)` is.
- Tell **pivot** columns from **free** columns.
- Write the **special solutions** of `Ax = 0`.
- Find the **reduced row echelon form** `R` (rref).
- Write the **complete solution** of `Ax = b` as one piece plus the nullspace.
- Say how many solutions exist: none, one, or infinitely many.
- Do all of this with `sympy` in Python.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Nullspace `N(A)`** | All vectors `x` with `Ax = 0`. Always contains `0`. |
| **Pivot column** | A column with a leading `1` after elimination. |
| **Free column / variable** | A column with no pivot. You can choose its value. |
| **Special solution** | A nullspace vector found by setting one free variable to `1`. |
| **rref / `R`** | Reduced row echelon form: the simplest form of `A`. |
| **Particular solution** | One single answer `x` that solves `Ax = b`. |
| **Complete solution** | The particular solution **plus** the whole nullspace. |
| **Rank** | The number of pivots. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~2.5 hours*
- [ ] Watch **MIT 18.06 Lecture 7 — "Solving Ax = 0: pivot variables, special
      solutions"** (OCW / YouTube).
- [ ] Watch **MIT 18.06 Lecture 8 — "Solving Ax = b: row reduced echelon form R"**
      (OCW / YouTube).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 3.2, 3.3, and 3.4**
      (nullspace, complete solution, rank).

> 🌟 Big idea: **The complete solution of `Ax = b` is one particular solution
> plus everything in the nullspace:** `x = x_particular + x_nullspace`.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **3Blue1Brown — Ch 7 "Inverse matrices, column space and null space" (the null-space part)** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **Khan Academy — "Vectors and spaces" → "Null space and column space" (Null space 1–3, "Solving Ax = 0")** → https://www.khanacademy.org/math/linear-algebra
- 💻 **SymPy docs — "Matrices" reference: `Matrix.rref()` and `Matrix.nullspace()`** → https://docs.sympy.org/latest/modules/matrices/matrices.html
- 🎥 **Dr. Trefor Bazett — "Null Space and Column Space" + "Special Solutions to Ax = 0"** videos → https://www.youtube.com/@DrTreforBazett
- 🎥 **Professor Leonard — "Homogeneous Systems / Null Space"** lecture → https://www.youtube.com/@ProfessorLeonard
- 🎓 **Stanford EE263 — Lecture 3 "Linear algebra review" (nullspace), notes set 3** → https://ee263.stanford.edu/

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~45 min*

**The nullspace `N(A)`** is **all solutions `x` to `Ax = 0`**.
- It always contains the zero vector `0` (because `A·0 = 0`).
- It is a **subspace** (add two solutions, still a solution; scale a solution,
  still a solution).

**Pivots and free variables.** Do elimination on `A`.
- A column that gets a **pivot** (a leading entry) is a **pivot column**.
- A column with **no pivot** is a **free column**. Its variable is **free** —
  you may choose any value for it.

The number of pivots is the **rank** `r`.
Free variables = (number of columns) − `r`.

**Special solutions.** To describe the whole nullspace, build one solution per
free variable:
- Set **that** free variable to `1`, all **other** free variables to `0`.
- Solve for the pivot variables.
- Each choice gives one **special solution**.

The nullspace is all combinations of these special solutions.

**Reduced row echelon form `R` (rref).** Keep going with elimination until:
- every pivot is `1`, and
- each pivot is the **only** nonzero number in its column.

`R` makes the special solutions easy to read off.

**The complete solution of `Ax = b`:**
```
x = x_particular + x_nullspace
```
- `x_particular` is **one** answer that solves `Ax = b`
  (set all free variables to `0` and solve).
- `x_nullspace` is **any** vector from `N(A)` (combinations of special solutions).

**How many solutions?** It depends on pivots and rank:
- **No solution** — if `b` is not in the column space.
- **Exactly one** — if a solution exists and there are **no free variables**
  (rank = number of columns).
- **Infinitely many** — if a solution exists and there **is** at least one free
  variable (you can add any nullspace vector).

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~1.5 hours*
We use **sympy** here because it gives exact rref and nullspace.
- [ ] Get the rref and the pivot columns:
  ```python
  from sympy import Matrix
  A = Matrix([[1, 2, 2, 2],
              [2, 4, 6, 8],
              [3, 6, 8, 10]])
  R, pivots = A.rref()
  print(R)
  print("pivot columns:", pivots)   # the rest are free
  ```
- [ ] Get the **special solutions** (a basis of the nullspace):
  ```python
  ns = A.nullspace()
  for s in ns:
      print(s.T)
  ```
- [ ] **Verify** each special solution really gives `0`:
  ```python
  for s in ns:
      print(A @ s)   # should be the zero vector
  ```
- [ ] Build a **complete solution** for a small `Ax = b` and check it:
  ```python
  b = Matrix([1, 2, 3])         # pick a b that is solvable
  xp = A.solve_least_squares(b) # one particular-style solution
  print(A @ xp - b)             # should be ~0 if b is reachable
  ```
  Then add any special solution to `xp` and confirm `A @ x − b` is still ~0.

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with `sympy`.
- [ ] For `A = [[1, 2, 3], [2, 4, 6]]` (a 2×3 matrix):
      do elimination, find the **pivot** and **free** variables, and write the
      **special solutions**. Describe the nullspace in words (a line? a plane?).
- [ ] For a small `Ax = b` of your choice, find **one particular solution** and
      then write the **complete solution** `x = x_p + x_nullspace`.
- [ ] Give one example each of a system with **no** solution, **one** solution,
      and **infinitely many** solutions. Explain using pivots/free variables.
- [ ] **From the MIT psets:** do Strang Section **3.2 and 3.3** problems
      (a few each). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~45 min*
- [ ] Write `nullspace_basis(A)` using `sympy` `.nullspace()` and print each
      special solution.
- [ ] Write a function that prints the **rank**, the **number of free variables**,
      and whether `Ax = 0` has **only `0`** or **infinitely many** solutions.
- [ ] Take a matrix, get its special solutions, and confirm with a loop that
      `A @ s` is the zero vector for every special solution `s`.
- [ ] Build a complete solution to a chosen `Ax = b`, then test **5 random**
      nullspace combinations added to `x_particular` — every one should still
      solve `Ax = b`.

---

## ✅ Can I do this? (self-check)
- [ ] I can say what the **nullspace** is and why it contains `0`.
- [ ] I can tell **pivot** columns from **free** columns.
- [ ] I can write the **special solutions** of `Ax = 0`.
- [ ] I can write the **complete solution** `x = x_p + x_nullspace`.
- [ ] I can say when a system has **none / one / infinitely many** solutions.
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
⬅️ Back: [`04-vector-spaces.md`](04-vector-spaces.md) · ➡️ Next: [`06-basis-dimension.md`](06-basis-dimension.md)
