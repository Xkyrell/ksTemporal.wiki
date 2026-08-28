## Creating a Temporal

```java
Temporal temporal = Temporal.of(1L, TemporalUnit.HOURS);
```
You can also create a value from milliseconds:
```java
Temporal temporal = Temporal.of(3600000L);
```
For a mutable temporal value, use `Temporal.ofFast`
```java
Temporal temporal = Temporal.ofFast(3600000L);
```

## Creating a Difference
Create a temporal value from the difference between two timestamps:
```java
Temporal temporal = Temporal.between(start, end);
```

## Time Operations
Temporal values support operations with both temporal units and other temporal values.

Add or subtract time using a `TemporalUnit` or another temporal value:

```java
Temporal duration = Temporal.of(1L, TemporalUnit.HOURS)
        .plus(2L, TemporalUnit.MINUTES);

Temporal additional = Temporal.of(30L, TemporalUnit.SECONDS);
Temporal result = duration.minus(additional); // 1 hour 1 minute 30 seconds
```

## Custom Operations
Use `Temporal#operation` to apply custom logic to the temporal value:
```java
result.operation(millis -> {
    long randomValue = (new Random()).nextLong() % (millis + 1);

    if (randomValue < 0) {
        randomValue = -randomValue;
    }

    return randomValue;
});
```
The operation receives the current value in milliseconds and returns the new value in milliseconds.

## Getting Values
Get a value using a specific `TemporalUnit`:
```java
long minutes = result.get(TemporalUnit.MINUTES); // 1 minute
long seconds = result.get(TemporalUnit.SECONDS); // 90 seconds
long millis = result.get(TemporalUnit.MILLIS); // 3690000 milliseconds
```

## Java Time Conversions

`TemporalConversions` provides conversions between temporal values and Java time types.

See [`TemporalConversions`](https://github.com/Xkyrell/ksTemporal/blob/main/temporal-core/src/main/java/me/xkyrell/temporal/TemporalConversions.java) for more details.
