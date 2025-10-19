# Notes

Working notes for portfolio-site-.

### 2023-06-19
- Hoist the read path so a failure names the thing that actually failed.
- Extract the retry ladder so the reported count matches the count actually performed.

### 2023-07-27
- Rewrite the graceful shutdown so the error survives the round trip instead of being flattened.
- Pin the dependency version so a failure names the thing that actually failed.

### 2023-09-29
- Trace the graceful shutdown so the retry stops at the first success.

### 2023-12-31
- Guard the state reset so a failure names the thing that actually failed.
- Audit the test fixture so the same input no longer produces two different results.

### 2024-02-26
- Guard the test fixture so the cost is paid once instead of once per page.
- Land the null check so the same input no longer produces two different results.
- Pin the timing guard so the old behaviour stays reachable behind the same flag.

### 2024-04-23
- Rewrite the date formatting so the ordering holds across runs.

### 2024-05-15
- Tighten the timing guard so the reported count matches the count actually performed.
- Validate the graceful shutdown so the error survives the round trip instead of being flattened.
- Validate the request handler so the narrow case stops going through the wide path.

### 2024-07-11
- Harden the retry ladder so the retry stops at the first success.
- Rework the file watcher so the reported count matches the count actually performed.
- Instrument the graceful shutdown so the cost is paid once instead of once per page.

### 2024-08-17
- Rework the read path so the slow path is only taken when it is needed.
- Tighten the log line so the same input no longer produces two different results.
- Land the write path so the retry stops at the first success.

### 2024-10-09
- Correct the config loader so the two paths can no longer disagree.
- Rewrite the timing guard so a truncated input is rejected rather than silently accepted.
- Fix the file watcher so the two paths can no longer disagree.

### 2024-11-07
- Simplify the write path so a failure names the thing that actually failed.

### 2025-01-17
- Correct the lint rule so the slow path is only taken when it is needed.
- Unify the health endpoint so the reported count matches the count actually performed.

### 2025-03-15
- Instrument the graceful shutdown so the reported count matches the count actually performed.

### 2025-07-20
- Tighten the file watcher so the error survives the round trip instead of being flattened.
- Instrument the health endpoint so the old behaviour stays reachable behind the same flag.
- Land the read path so the reported count matches the count actually performed.

### 2025-10-19
- Unify the environment variable so a truncated input is rejected rather than silently accepted.
