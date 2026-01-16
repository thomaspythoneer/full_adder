# Structural Modeling of a Full Adder in Verilog HDL

## 1. Introduction

A **full adder** is a fundamental combinational logic block used to perform the addition of three one-bit binary inputs. It forms the core building block of multi-bit arithmetic circuits such as **ripple-carry adders**, **carry look-ahead adders**, and **arithmetic logic units (ALUs)**.

**Structural modeling** in Verilog describes a digital circuit by explicitly instantiating and interconnecting smaller submodules (such as half adders and logic gates). This approach closely mirrors the **actual hardware structure**, making it valuable for understanding circuit composition and data flow.

---

## 2. Difference Between Behavioral and Structural Modeling

| Aspect              | Behavioral Modeling      | Structural Modeling      |
| ------------------- | ------------------------ | ------------------------ |
| Description level   | What the circuit does    | How the circuit is built |
| Coding style        | `always` / `assign`      | Module instantiation     |
| Abstraction         | High                     | Low                      |
| Hardware visibility | Limited                  | Explicit                 |
| Educational value   | Functional understanding | Hardware understanding   |

Structural modeling is particularly important when learning **hierarchical design** and **hardware reuse**.

---

## 3. Functional Specification of a Full Adder

### Inputs

* `a` – First operand bit
* `b` – Second operand bit
* `cin` – Carry input

### Outputs

* `sum` – Sum output
* `carry` – Carry output

### Truth Table

| a | b | cin | sum | carry |
| - | - | --- | --- | ----- |
| 0 | 0 | 0   | 0   | 0     |
| 0 | 0 | 1   | 1   | 0     |
| 0 | 1 | 0   | 1   | 0     |
| 0 | 1 | 1   | 0   | 1     |
| 1 | 0 | 0   | 1   | 0     |
| 1 | 0 | 1   | 0   | 1     |
| 1 | 1 | 0   | 0   | 1     |
| 1 | 1 | 1   | 1   | 1     |

---

## 4. Structural Design Approach

A full adder can be structurally implemented using **two half adders and one OR gate**.

### Design Breakdown

1. **Half Adder 1**

   * Adds `a` and `b`
   * Produces intermediate sum `s1` and carry `c1`

2. **Half Adder 2**

   * Adds `s1` and `cin`
   * Produces final `sum` and carry `c2`

3. **OR Gate**

   * Combines carries `c1` and `c2` to generate final `carry`

---

## 5. Why Structural Modeling is Important

* Reflects **actual hardware composition**
* Encourages **modular and hierarchical design**
* Simplifies debugging of large designs
* Enables reuse of verified submodules
* Essential for understanding datapath construction

---

## 6. Verification Strategy

The structural full adder is verified using a testbench that:

* Applies all 8 input combinations
* Observes `sum` and `carry`
* Compares outputs with the expected truth table

Structural modeling does not change functionality—only implementation style—so verification results must match behavioral models exactly.

---

## 7. Learning Outcomes

* Understanding of hierarchical digital design
* Ability to decompose complex circuits into simpler blocks
* Clear distinction between modeling styles in Verilog
* Preparation for larger arithmetic circuit design

---

## 8. Conclusion

This project demonstrates the **structural modeling of a full adder** using Verilog HDL by interconnecting two half adders and an OR gate. Structural modeling provides insight into hardware organization and is a critical step toward mastering scalable and reusable digital system design.

---
