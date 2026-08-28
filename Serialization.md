ksTemporal provides built-in serializers for compact and human-readable temporal values.
## Basic Usage

### Compact

`CompactTemporalSerializer` provides a compact representation such as `01:20:30`.

```java
Temporal temporal = Temporal.of(1L, TemporalUnit.HOURS)
        .plus(20L, TemporalUnit.MINUTES)
        .plus(30L, TemporalUnit.SECONDS);

CompactTemporalSerializer serializer = CompactTemporalSerializer.compact();
String result = serializer.serialize(temporal); // 01:20:30
```
Deserialize a value using the same serializer:
```java
Temporal temporal = serializer.deserialize("01:20:30");
```
### Textual

`TextualTemporalSerializer` provides a human-readable representation:
```java
Temporal temporal = Temporal.of(1L, TemporalUnit.HOURS)
        .plus(20L, TemporalUnit.MINUTES)
        .plus(30L, TemporalUnit.SECONDS);

TextualTemporalSerializer serializer = TextualTemporalSerializer.textual();
String result = serializer.serialize(temporal); // 1hour 20minutes 30seconds
```
Deserialize a value using the same serializer:
```java
Temporal temporal = serializer.deserialize("1hour 20minutes 30seconds");
```

## Custom Formats
The built-in formats can be customized when the default representation does not fit your needs.

### Compact
```java
CompactTemporalFormat format = CompactTemporalFormat.builder()
        .delimiter(unit -> unit == TemporalUnit.SECONDS ? "." : ":")
        .firstUnit(TemporalUnit.HOURS)
        .lastUnit(TemporalUnit.MILLIS)
        .leadingZero(true)
        .build();

String result = serializer.serialize(temporal, format); // 01:20:30.000
```
The same format can be used for deserialization:
```java
Temporal temporal = serializer.deserialize("01:20:30.000", format);
```

### Textual
```java
TextualTemporalFormat defaultFormat = TextualTemporalFormat.defaults();
TextualTemporalFormat format = TextualTemporalFormat.builder()
        .delimiter((__, currentUnit, totalUnits) ->
                currentUnit < (totalUnits - 1) ? ", " : " and "
        )
        .namedUnits(defaultFormat.getNamedUnitProviders()) // // e.g. "hour", "minute", "second"
        .firstUnit(defaultFormat.getFirstUnit())
        .lastUnit(defaultFormat.getLastUnit())
        .unitSpacing()
        .build();

String result = serializer.serialize(temporal, format); // 1 hour, 20 minutes and 30 seconds
```
The custom format can also be used for deserialization:
```java
Temporal temporal = serializer.deserialize("1 hour, 20 minutes and 30 seconds", format);
```

## Multiple Formats
Multiple formats can be provided when deserializing a value. The serializer tries the available formats until one can parse the input.
```java
List<CompactTemporalFormat> formats = Arrays.asList(
        CompactTemporalFormat.shortDefaults(),
        CompactTemporalFormat.defaults()
);

Temporal temporal = serializer.deserialize("03:02:01", formats);
Temporal shortTemporal = serializer.deserialize("00:03", formats);
```
The same approach is available for textual formats.

### Zero Value Policies

Use `TextualZeroPolicy` to control whether zero values temporal units are included in the result.

Three built-in policies are available:

- `TextualZeroPolicy.ALWAYS` - always includes zero values units.
- `TextualZeroPolicy.REQUIRED` - includes zero values units when required by the remaining units.
- `TextualZeroPolicy.NEVER` - never includes zero values units.

Configure the policy through `TextualTemporalFormat`.

For example:
```
ALWAYS - 1hour 0minutes 30seconds 0 milliseconds
REQUIRED - 1hour 0minutes 30seconds
NEVER - 1hour 30seconds
```
TextualZeroPolicy can also be implemented to provide custom zero values handling.

## Custom Serializers
You can implement your own serializer when you need a completely different representation or serialization behavior.<br>
A custom serializer can use its own format and serialization logic while following the same TemporalSerializer API.
```java
public final class MyTemporalSerializer implements TemporalSerializer<Temporal, MyTemporalFormat, String> {

    @Override
    public String serialize(@NotNull Temporal temporal, @NotNull MyTemporalFormat format) {
        // Custom serialization logic
    }

    @Override
    public Temporal deserialize(@NotNull String input, @NotNull MyTemporalFormat format) {
        // Custom deserialization logic
    }
}
```
A custom serializer can also define its own `TemporalFormat`