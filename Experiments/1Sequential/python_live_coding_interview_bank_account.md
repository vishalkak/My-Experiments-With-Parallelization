# Python Live-Coding Interview: Bank Account

**Duration:** 1 Hour  
**Format:** Live coding & design discussion  

---

## 1. Overview

This interview focuses on your ability to:
* Design clean, maintainable Python code and clear interfaces.
* Collaborate with a stakeholder (your interviewer) to clarify requirements and edge cases.
* Follow a **Test-Driven Development (TDD)** workflow.

---

## 2. Constraints & Expectations

* **Python Version:** Python 3.7+
* **Allowed Libraries:** Python standard library **only**, with the sole exception of `pytest` for testing (you are also welcome to use `unittest`).
* **TDD Approach:** Please follow a test-first workflow:
  1. Create a skeleton of your class and method signatures (e.g., returning `None` or `pass`).
  2. Write tests first and run them to verify they fail.
  3. Implement the method bodies.
  4. Re-run your tests to verify they pass.
* **Pragmatism:** Given the 1-hour time limit, you are **not** expected to write tests for every trivial detail. Use your judgment, and feel free to ask the interviewer at any time to confirm requirements or edge cases.

---

## 3. Task 1: Basic Account

### Requirements
Design and build a `BankAccount` class that supports the following actions:

1. **`deposit`** — Put money into the account.
   * `timestamp`: when the money is being deposited
   * `amount`: how much money is being deposited
2. **`withdraw`** — Take money out of the account.
   * `timestamp`: when the money is being withdrawn
   * `amount`: how much money is being withdrawn
3. **`show_balance`** — Show the balance of the account at a given point in time.
   * `timestamp`: the point-in-time for which to show the balance

---

*Tip: Before diving into implementation, take a couple of minutes to clarify any assumptions or edge cases with your interviewer.*