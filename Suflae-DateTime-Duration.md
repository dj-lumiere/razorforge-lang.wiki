# DateTime and Duration in Suflae

## Duration Type

Duration represents time spans with literal support:

### Duration Literals

```suflae
let nano = 100ns      # Nanoseconds
let micro = 50us      # Microseconds
let milli = 200ms     # Milliseconds
let second = 30s      # Seconds
let minute = 5m       # Minutes
let hour = 2h         # Hours
let day = 3d          # Days
let week = 1w         # Weeks

# Combining durations
let timeout = 2h + 30m + 45s
```

### Duration Operations

```suflae
let d1 = 1h
let d2 = 30m

# Duration arithmetic
let sum = d1 + d2     # 1h 30m
let diff = d1 - d2    # 30m
let scaled = d1 * 2   # 2h
let divided = d1 / 2  # 30m
```

## DateTime Type

DateTime represents points in time:

### Creating DateTime

```suflae
let now = DateTime.now()
let epoch = DateTime.epoch()
let custom = DateTime(year: 2024, month: 12, day: 25, hour: 15, minute: 30, second: 0)

# From timestamp
let from_unix = DateTime.from_timestamp(1234567890)
```

### DateTime Operations

```suflae
let start = DateTime.now()
let duration = 1h

# DateTime + Duration
let end = start + duration

# DateTime - DateTime -> Duration
let elapsed = end - start  # Returns Duration

# DateTime - Duration
let earlier = start - 30m
```

## Combined Usage

```suflae
routine schedule_task():
    let now = DateTime.now()
    let delay = 30s
    let run_at = now + delay

    unless run_at > now:
        show("Invalid schedule time")
        return

    show(f"Task scheduled for {run_at}")

# Measuring execution time
routine measure_work():
    let start = DateTime.now()
    do_work()
    let elapsed = DateTime.now() - start
    show(f"Took {elapsed.total_seconds()}s")

# Scheduling
routine schedule_reminder():
    let meeting = DateTime(year: 2024, month: 1, day: 15, hour: 14, minute: 0, second: 0)
    let reminder = meeting - 15m  # 15 minutes before
    show(f"Reminder set for {reminder}")

# Timeouts
routine with_timeout():
    let timeout = 5s
    let deadline = DateTime.now() + timeout
```

## Practical Examples

### Retry with Backoff

```suflae
routine retry_with_backoff!(operation: Routine<Result<T>>, max_attempts: Integer) -> T:
    var delay = 100ms

    for attempt in 1 to max_attempts:
        when operation():
            else value => return value
            is Crashable e if attempt < max_attempts:
                alert(f"Attempt {attempt} failed, retrying in {delay}...")
                sleep(delay)
                delay = delay * 2  # Exponential backoff
            is Crashable e => throw e
```

### Rate Limiting

```suflae
entity RateLimiter:
    var last_request: DateTime
    var min_interval: Duration

routine RateLimiter.wait_if_needed():
    let elapsed = DateTime.now() - me.last_request
    if elapsed < me.min_interval:
        sleep(me.min_interval - elapsed)
    me.last_request = DateTime.now()
```

## See Also

- [Suflae Core](Suflae-Core.md) - Core types including Duration
- [RazorForge DateTime Duration](RazorForge-DateTime-Duration.md) - RazorForge version
