# DateTime and Duration

## Duration Type

Duration represents time spans with literal support:

### Duration Literals

```razorforge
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

```razorforge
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

```razorforge
let now = DateTime.now()
let epoch = DateTime.epoch()
let custom = DateTime(2024, 12, 25, 15, 30, 0)

# From timestamp
let from_unix = DateTime.from_timestamp(1234567890)
```

### DateTime Operations

```razorforge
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

```razorforge
# Measuring execution time
let start = DateTime.now()
do_work()
let elapsed = DateTime.now() - start
display("Took {elapsed.total_seconds()}s")

# Scheduling
let meeting = DateTime(2024, 1, 15, 14, 0, 0)
let reminder = meeting - 15m  # 15 minutes before

# Timeouts
let timeout = 5s
let deadline = DateTime.now() + timeout
```

## Cake Usage

Cake has the same DateTime and Duration support:

```cake
recipe schedule_task():
    let now = DateTime.now()
    let delay = 30s
    let run_at = now + delay
    
    unless run_at > now:
        display("Invalid schedule time")
        return
    
    display("Task scheduled for {run_at}")
```