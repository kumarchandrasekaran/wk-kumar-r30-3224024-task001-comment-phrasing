# Preventive Measures in Software Development

Preventive measures are proactive practices that reduce the likelihood of defects, security vulnerabilities, and system failures before they occur.

## Input Validation

Always validate data at the boundaries of your system. Reject unexpected input early to prevent downstream errors and injection attacks.

```python
def process_age(age):
    # Reject non-integer input before any business logic runs
    if not isinstance(age, int):
        raise TypeError("Age must be an integer")
    # Enforce a sensible range to prevent overflow and logical errors
    if age < 0 or age > 150:
        raise ValueError("Age must be between 0 and 150")
    return age
```

## Error Handling

Anticipate failure modes and handle them explicitly rather than letting exceptions propagate unchecked.

```python
def read_config(path):
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # Provide a clear message so operators know exactly what is missing
        raise RuntimeError(f"Configuration file not found: {path}")
    except PermissionError:
        # Distinguish permission issues from missing-file issues for faster diagnosis
        raise RuntimeError(f"Insufficient permissions to read: {path}")
```

## Defensive Assertions

Use assertions to document and enforce invariants that must always hold true inside your code.

```python
def compute_ratio(numerator, denominator):
    # Guard against division by zero; this should never happen if callers are correct
    assert denominator != 0, "Denominator must not be zero"
    return numerator / denominator
```

## Immutability

Prefer immutable data structures to prevent accidental mutation that can introduce subtle bugs.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    # frozen=True makes all fields read-only after construction
    x: float
    y: float
```

## Principle of Least Privilege

Grant the minimum permissions necessary. This limits the blast radius when something goes wrong.

```python
def get_readonly_connection(db_url):
    # Connect with a read-only user so accidental writes are impossible
    return connect(db_url, user="readonly_user")
```

## Logging and Monitoring

Record meaningful events so that issues can be detected and diagnosed quickly.

```python
import logging

logger = logging.getLogger(__name__)

def transfer_funds(from_account, to_account, amount):
    # Log the intent before acting so partial failures are traceable
    logger.info("Initiating transfer of %.2f from %s to %s", amount, from_account, to_account)
    _execute_transfer(from_account, to_account, amount)
    # Confirm completion so the audit trail is complete
    logger.info("Transfer completed successfully")
```

## Summary

| Measure | Purpose |
|---|---|
| Input validation | Reject bad data at the boundary |
| Error handling | Recover gracefully from anticipated failures |
| Defensive assertions | Enforce invariants inside the code |
| Immutability | Prevent accidental state mutation |
| Least privilege | Limit the impact of mistakes |
| Logging | Enable fast detection and diagnosis |