# Interviewer Guide & Assessment Pack: Python Bank Account

**Role:** Interviewer / Stakeholder Reference (Confidential — Do Not Share with Candidate)  
**Format:** 1-Hour Live-Coding & Design Session  
**Allowed Stack:** Python 3.7+ standard library + `pytest` or `unittest`

---

## 1. Plain-English Overview of the Exercise

The candidate is building a **point-in-time Bank Account** ledger that supports:
1. **`deposit(timestamp, amount)`** — Adding funds at a specific timestamp.
2. **`withdraw(timestamp, amount)`** — Removing funds at a specific timestamp.
3. **`show_balance(timestamp)`** — Querying what the balance was at a given moment in time.

**Key concept:** If £100 is deposited at 10:00 and £40 is withdrawn at 11:00, calling `show_balance` at 10:30 must return **£100**, whereas calling it at 12:00 must return **£60**—even if transactions were recorded out of chronological order.

---

## 2. Session Timeline & Questions to Ask

### Minutes 0–10: Requirements Clarification & Skeleton
* **What to expect:** Before writing logic, a strong candidate clarifies types (`datetime` vs. strings/epochs; `Decimal` or integer cents vs. `float`) and business rules (overdrafts, zero/negative amounts, out-of-order timestamps, balance before first transaction).
* **Prompt if they rush:** *"Before you lock in your design, are there any rules or edge cases you'd like to confirm with me as the stakeholder?"*
* **Default stakeholder answers (if asked):**
  * Use Python `datetime` for timestamps and `Decimal` (or integer pence/cents) for money.
  * Reject `0` or negative amounts with an error.
  * Do not allow overdrafts (balance cannot drop below zero).
  * Transactions may arrive out of chronological order.

### Minutes 10–40: TDD Loop & Core Implementation (Task 1)
* **What to expect:**
  1. Writes an empty `BankAccount` class and method signatures (`pass` / `return None`) with type hints.
  2. Writes a small failing test first and runs `pytest`/`unittest`.
  3. Implements just enough logic to pass, then repeats for deposits, withdrawals, point-in-time queries, and error cases.
* **Questions to ask while they code:**
  * *"Why did you choose that data structure to store transactions?"*
  * *"How are you representing money and time here, and are there any edge cases with that choice?"*
  * *"Walk me through what happens if `show_balance` is called for a time before any transaction occurred."*

### Minutes 40–55: Edge Cases, Refactoring & Optional Task 2
* If they finish Task 1 early, share **Task 2**:
  * Add a chronological **statement generator** (with optional start/end timestamps and running balance).
  * Add an **interest or fee policy** cleanly separated from `BankAccount` (e.g., via an interface/protocol or injected calculator).
* **Wrap-up questions:**
  * *"What part of your code feels rushed because of the time limit, and how would you improve it with another 30 minutes?"*
  * *"How would your current `show_balance` perform if an account had 5 million transactions, and how could you optimize it?"*

---

## 3. Complete Reference Solution (Task 1 + Task 2)

> **Note:** Candidates do not need to match this code verbatim. Look for clean structure, clear naming, sensible edge-case handling, and working tests.

### Application Code (`bank_account.py`)

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime
from decimal import Decimal
from typing import List, Optional, Protocol


class InsufficientFundsError(ValueError):
    """Raised when a withdrawal exceeds the available balance at that timestamp."""


@dataclass(frozen=True)
class Transaction:
    timestamp: datetime
    amount: Decimal  # Positive = deposit, Negative = withdrawal
    description: str = ""


class InterestPolicy(Protocol):
    """Interface for calculating interest (Task 2 extensibility example)."""

    def calculate(self, balance: Decimal) -> Decimal:
        ...


@dataclass(frozen=True)
class FlatRateInterest:
    annual_rate: Decimal  # e.g., Decimal("0.05") for 5%

    def calculate(self, balance: Decimal) -> Decimal:
        if balance <= Decimal("0"):
            return Decimal("0")
        return (balance * self.annual_rate).quantize(Decimal("0.01"))


class BankAccount:
    def __init__(self) -> None:
        self._transactions: List[Transaction] = []

    def deposit(self, timestamp: datetime, amount: Decimal) -> None:
        self._validate_positive_amount(amount)
        self._transactions.append(
            Transaction(timestamp=timestamp, amount=amount, description="DEPOSIT")
        )

    def withdraw(self, timestamp: datetime, amount: Decimal) -> None:
        self._validate_positive_amount(amount)
        if amount > self.show_balance(timestamp):
            raise InsufficientFundsError("Insufficient funds at the given timestamp.")
        self._transactions.append(
            Transaction(timestamp=timestamp, amount=-amount, description="WITHDRAWAL")
        )

    def show_balance(self, timestamp: datetime) -> Decimal:
        return sum(
            (tx.amount for tx in self._transactions if tx.timestamp <= timestamp),
            Decimal("0"),
        )

    # --- Task 2 Extensions (Optional) ---

    def generate_statement(
        self,
        start: Optional[datetime] = None,
        end: Optional[datetime] = None,
    ) -> List[str]:
        ordered = sorted(self._transactions, key=lambda tx: tx.timestamp)
        running_balance = Decimal("0")
        lines: List[str] = []

        for tx in ordered:
            running_balance += tx.amount
            if start and tx.timestamp < start:
                continue
            if end and tx.timestamp > end:
                continue
            lines.append(
                f"{tx.timestamp.isoformat()} | {tx.description:<10} | "
                f"{tx.amount:+.2f} | Balance: {running_balance:.2f}"
            )
        return lines

    def apply_interest(self, timestamp: datetime, policy: InterestPolicy) -> Decimal:
        current_balance = self.show_balance(timestamp)
        interest = policy.calculate(current_balance)
        if interest > Decimal("0"):
            self._transactions.append(
                Transaction(timestamp=timestamp, amount=interest, description="INTEREST")
            )
        return interest

    @staticmethod
    def _validate_positive_amount(amount: Decimal) -> None:
        if amount <= Decimal("0"):
            raise ValueError("Transaction amount must be positive.")
```

### Complete Test Suite (`test_bank_account.py`)

```python
from datetime import datetime, timedelta
from decimal import Decimal
import pytest

from bank_account import (
    BankAccount,
    FlatRateInterest,
    InsufficientFundsError,
)


def test_initial_balance_is_zero() -> None:
    account = BankAccount()
    t0 = datetime(2026, 1, 1, 9, 0)
    assert account.show_balance(t0) == Decimal("0")


def test_deposit_and_withdraw_point_in_time() -> None:
    account = BankAccount()
    t1 = datetime(2026, 1, 1, 10, 0)
    t2 = t1 + timedelta(hours=1)
    t3 = t1 + timedelta(hours=2)

    account.deposit(t1, Decimal("100.00"))
    account.withdraw(t3, Decimal("35.50"))

    assert account.show_balance(t1) == Decimal("100.00")
    assert account.show_balance(t2) == Decimal("100.00")
    assert account.show_balance(t3) == Decimal("64.50")


def test_out_of_order_transactions() -> None:
    account = BankAccount()
    t1 = datetime(2026, 1, 1, 10, 0)
    t2 = t1 + timedelta(hours=1)

    account.deposit(t2, Decimal("50.00"))
    account.deposit(t1, Decimal("25.00"))

    assert account.show_balance(t1) == Decimal("25.00")
    assert account.show_balance(t2) == Decimal("75.00")


def test_invalid_amounts_and_overdraft() -> None:
    account = BankAccount()
    t1 = datetime(2026, 1, 1, 10, 0)

    with pytest.raises(ValueError):
        account.deposit(t1, Decimal("0"))

    with pytest.raises(ValueError):
        account.withdraw(t1, Decimal("-10.00"))

    account.deposit(t1, Decimal("20.00"))
    with pytest.raises(InsufficientFundsError):
        account.withdraw(t1 + timedelta(minutes=5), Decimal("25.00"))


def test_statement_and_interest_extension() -> None:
    account = BankAccount()
    t1 = datetime(2026, 1, 1, 10, 0)
    t2 = datetime(2026, 1, 2, 10, 0)
    t3 = datetime(2026, 1, 3, 10, 0)

    account.deposit(t1, Decimal("100.00"))
    account.withdraw(t2, Decimal("20.00"))
    interest = account.apply_interest(t3, FlatRateInterest(Decimal("0.05")))

    assert interest == Decimal("4.00")
    assert account.show_balance(t3) == Decimal("84.00")
    statement = account.generate_statement()
    assert len(statement) == 3
    assert "Balance: 84.00" in statement[-1]
```

---

## 4. Code Review Checklist

* [ ] **Money & Time Representation:** Uses `Decimal` or integer minor units (cents/pence) for money and `datetime` for timestamps (or clearly explains trade-offs if using primitives).
* [ ] **Point-in-Time Accuracy:** `show_balance(timestamp)` evaluates only transactions at or before `timestamp` (`<=`), rather than returning a single mutable balance that ignores time.
* [ ] **Validation & Error Handling:** Rejects non-positive amounts (`<= 0`) and enforces overdraft rules cleanly with meaningful exceptions.
* [ ] **Pythonic Craft & Modularity:** Follows PEP 8 naming, uses type annotations, models transactions cleanly (e.g., `@dataclass`), and avoids monolithic functions.
* [ ] **Meaningful Tests:** Uses `pytest` or `unittest` with clear assertions covering initial state, deposits/withdrawals, point-in-time queries, out-of-order events, and invalid inputs.

---

## 5. Candidate Assessment Scorecard (1–4 Scale)

| Competency | 1 — Weak / Red Flag | 2 — Mixed / Needs Guidance | 3 — Solid Hands-On Engineer | 4 — Strong / Senior Signal |
| :--- | :--- | :--- | :--- | :--- |
| **1. Problem Clarification** | Jumps straight into coding; misses point-in-time requirement or edge cases | Clarifies only when prompted; handles basic happy path | Asks smart questions upfront about types, overdrafts, and ordering | Proactively surfaces subtle edge cases (retroactive withdrawals, precision, ties) |
| **2. TDD & Testing Discipline** | Writes all code first; adds 1–2 superficial tests at the end (or none) | Writes tests after implementation or misses key failure cases | Follows skeleton → failing test → implementation loop; tests edge cases | Uses TDD naturally to drive design; tests are fast, readable, and thorough |
| **3. Python Craft & Design** | Messy script-style code, poor naming, ignores types/PEP 8, `float` money without awareness | Working class, slightly tangled logic or raw tuples/dicts instead of clear models | Clean class design, type hints, sensible data structures (`Decimal`, `datetime`, `dataclass`) | Idiomatic, modular, SOLID-aligned code that is effortless to read and extend |
| **4. Debugging & Communication** | Panics on errors; struggles to explain why code works or fails | Fixes bugs slowly; explanations are vague or overly jargon-heavy | Calmly reads tracebacks, debugs systematically, explains trade-offs clearly | Communicates like a collaborative teammate; spots bottlenecks and improvements unprompted |

### Scoring Summary
* **13–16 points:** **Strong Hire** — Demonstrated clear, practical, hands-on Python engineering skills.
* **10–12 points:** **Hire** — Solid capability (especially for mid-level roles) if there are no major red flags in TDD or communication.
* **Below 10 points:** **No Hire** — Struggled with core requirements, testing habits, or explaining their code.