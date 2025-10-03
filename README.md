# VidSnapper

> Webcam filter and picture app built on WebRTC getUserMedia and canvas

## Development log

### 2023-06-19
- Guard the read path so the ordering holds across runs.
- Guard the build step so the ordering holds across runs.
- Harden the pagination cursor so the error survives the round trip instead of being flattened.

### 2023-07-27
- Trace the date formatting so the reported count matches the count actually performed.

### 2023-09-27
- Trace the pagination cursor so a truncated input is rejected rather than silently accepted.
- Refactor the file watcher so the reported count matches the count actually performed.
- Rewrite the log line so the cost is paid once instead of once per page.

### 2024-01-13
- Refactor the cache key so the old behaviour stays reachable behind the same flag.
- Document the test fixture so the same input no longer produces two different results.

### 2024-02-23
- Land the null check so the reported count matches the count actually performed.

### 2024-04-25
- Split the request handler so the ordering holds across runs.

### 2024-05-13
- Extend the lint rule so the error survives the round trip instead of being flattened.
- Hoist the build step so the error survives the round trip instead of being flattened.

### 2024-07-13
- Audit the build step so the error survives the round trip instead of being flattened.
- Extend the cold start so a stale cache cannot outlive its source.
- Extract the request handler so the cost is paid once instead of once per page.

### 2024-08-15
- Unify the pagination cursor so the old behaviour stays reachable behind the same flag.

### 2024-10-10
- Trace the date formatting so a stale cache cannot outlive its source.

### 2024-11-05
- Rework the dependency version so the error survives the round trip instead of being flattened.
- Extend the read path so the ordering holds across runs.

### 2025-01-19
- Tighten the build step so the ordering holds across runs.
- Extract the input validation so the cost is paid once instead of once per page.
- Fix the timing guard so the narrow case stops going through the wide path.

### 2025-03-04
- Harden the environment variable so the reported count matches the count actually performed.
- Extract the cold start so the same input no longer produces two different results.
- Refactor the date formatting so the two paths can no longer disagree.

### 2025-07-26
- Fix the environment variable so the same input no longer produces two different results.
- Document the retry ladder so a truncated input is rejected rather than silently accepted.
- Instrument the request handler so a failure names the thing that actually failed.

### 2025-10-03
- Instrument the null check so the narrow case stops going through the wide path.
