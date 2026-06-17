# Step 1 — Vectors and Linear Combinations 🧭

> Goal: understand what a **vector** is, and the most important idea in the whole
> course: a **linear combination**.

**Estimated time:** 5–7 hours · **Difficulty:** ⭐⭐☆☆☆
**You need first:** [`00-getting-started.md`](00-getting-started.md)

---

## 🎯 What you will be able to do
- Say what a vector is, in numbers and as an arrow (a picture).
- Add vectors and multiply them by a number (a "scalar").
- Explain a **linear combination** and **what space** it fills.
- Compute a **dot product** and **length** and know what they mean.
- Do all of this in NumPy.

---

## 📖 Key words (simple meaning)
| Word | Simple meaning |
|---|---|
| **Vector** | A list of numbers, e.g. `[3, 4]`. Also an arrow from `0` to a point. |
| **Scalar** | A single number (it *scales* / stretches a vector). |
| **Linear combination** | Add vectors after multiplying each by a number: `c·v + d·w`. |
| **Span** | All the points you can reach with linear combinations of some vectors. |
| **Dot product** | A number that measures how much two vectors point the same way. |
| **Length / norm** | How long the arrow is. |

---

## 1. Learn (watch + read) 📺📖
⏱️ *Time needed: ~2 hours*
- [ ] Watch **MIT 18.06 Lecture 1 — "The geometry of linear equations"**
      (OCW / YouTube). Focus on **row picture vs column picture**.
- [ ] Watch **3Blue1Brown — "Vectors, what even are they?"** and
      **"Linear combinations, span, and basis vectors"** (great pictures).
- [ ] Read Strang, *Introduction to Linear Algebra*, **Sections 1.1 and 1.2**
      (vectors, linear combinations, lengths and dot products).

> 🌟 Big idea: **`Ax = b` has two pictures.** The *column picture* says
> "find the right linear combination of the columns of `A` to make `b`."
> This single idea runs through the whole course.

### 📚 Extra resources for this step
*(Each item says exactly which chapter/section/video to open.)*
- 🆓 **3Blue1Brown — Ch 1 "Vectors, what even are they?"** and **Ch 2 "Linear combinations, span and basis vectors"** → https://www.3blue1brown.com/topics/linear-algebra
- 🆓 **VMLS (Boyd) — §1.1–§1.4 (vectors, addition, scalar multiply, inner product)** and **Ch 3 "Norm and distance" (§3.1 norm, §3.4 angle)** → https://web.stanford.edu/~boyd/vmls/
- 🆓 **Immersive Linear Algebra — Chapter 2 "Vectors"** and **Chapter 3 "The Dot Product"** (drag the figures) → http://immersivemath.com/ila/
- 🆓 **Khan Academy — unit "Vectors and spaces" → the "Vectors" lessons** → https://www.khanacademy.org/math/linear-algebra
- 🎥 **Dr. Trefor Bazett — "What is a Vector?" + "Vector Addition and Scalar Multiplication"** → https://www.youtube.com/@DrTreforBazett
- 🎥 **MathTheBeautiful (Drexel) — Linear Algebra playlist, the first lessons on vectors** → https://www.youtube.com/@MathTheBeautiful

---

## 2. Core ideas (short notes) 📝
⏱️ *Time needed: ~30 min*

**A vector** is just a list of numbers, like `v = [3, 4]`. You can draw it as an
arrow from the origin `(0,0)` to the point `(3, 4)`.

**Two operations** make it a vector:
1. **Add** two vectors: `[1,2] + [3,4] = [4,6]` (add piece by piece).
2. **Scale** by a number: `2 · [1,2] = [2,4]`.

**Linear combination** = use both together: `c·v + d·w`.
Example: `2·[1,0] + 3·[0,1] = [2,3]`. By changing `c` and `d` you can reach
**every** point in the plane — those points are the **span** of `[1,0]` and `[0,1]`.

**Dot product:** `[a,b]·[c,d] = a·c + b·d` → one number.
- If it is `0`, the two vectors are **perpendicular** (90°). (Remember this!)
- The **length** of `v` is `sqrt(v · v)`.

---

## 3. 💻 Programming lab (Python + NumPy)
⏱️ *Time needed: ~1.5 hours*
Do these in your notebook.
- [ ] Create `v = np.array([3,4])`. Compute its length with `np.linalg.norm(v)`.
      Check by hand: `sqrt(3²+4²) = 5`.
- [ ] Compute a linear combination: `2*np.array([1,0]) + 3*np.array([0,1])`.
- [ ] Dot product two ways and check they match:
  ```python
  a = np.array([1,2,3]); b = np.array([4,5,6])
  print(np.dot(a,b), a @ b)
  ```
- [ ] Make two perpendicular vectors and confirm their dot product is `0`,
      e.g. `[1,2]` and `[2,-1]`.
- [ ] **Draw it** (Matplotlib): plot the arrows `[1,0]`, `[0,1]`, and their sum.
  ```python
  import matplotlib.pyplot as plt
  for vec,c in [([1,0],'r'),([0,1],'g'),([1,1],'b')]:
      plt.quiver(0,0,vec[0],vec[1],angles='xy',scale_units='xy',scale=1,color=c)
  plt.xlim(-1,2); plt.ylim(-1,2); plt.grid(); plt.show()
  ```

---

## 4. ✍️ Homework (theory / by hand)
⏱️ *Time needed: ~1.5 hours*
Do these on paper first, then check with code.
- [ ] Compute `3·[1,−2] − 2·[0,1]` by hand.
- [ ] Find a linear combination of `[1,1]` and `[1,−1]` that equals `[4,2]`.
      (Solve for `c` and `d`.)
- [ ] Compute the dot product of `[2,2,1]` and `[1,−2,2]`. Are they perpendicular?
- [ ] Find the length of `[2,3,6]`.
- [ ] **From the MIT psets:** do Strang Section **1.2** problems (a few of:
      1, 4, 10, 23). Add the exact problems you did in *My notes*.

## 5. 🧪 Practice (code it)
⏱️ *Time needed: ~1 hour*
- [ ] Write a function `my_dot(a, b)` using a loop (no `np.dot`) and test it
      against NumPy.
- [ ] Write `is_perpendicular(a, b)` that returns `True`/`False`.
- [ ] Generate 5 random 2D vectors and print each one's length, sorted shortest
      to longest.
- [ ] Given `[1,0]` and `[0,1]`, write code that makes 20 random linear
      combinations and scatter-plots the points. (You should fill the plane.)

---

## ✅ Can I do this? (self-check)
- [ ] I can explain a vector as numbers **and** as an arrow.
- [ ] I can compute a linear combination by hand.
- [ ] I know what the dot product being `0` means.
- [ ] I can explain the **column picture** of `Ax = b` in one sentence.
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
⬅️ Back: [`00-getting-started.md`](00-getting-started.md) · ➡️ Next: [`02-matrices.md`](02-matrices.md)
