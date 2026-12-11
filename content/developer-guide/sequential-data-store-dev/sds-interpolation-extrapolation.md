---
uid: sds-interpolation-extrapolation
---

# Interpolation and extrapolation

Interpolation and extrapolation settings control how SDS responds when a requested index does not match a stored data point.

- **Interpolation** controls behavior between stored points.
- **Extrapolation** controls behavior before the first or after the last stored point.

For read-time behavior tables and examples, see [Read data](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation).

## Where to configure settings

Configure interpolation and extrapolation settings when creating or updating types and streams in JSON payloads:

### [Type payload](#tab/type-payload)

```jsonc
{
  "Id": "MyType",
  "SdsTypeCode": 1,
  "InterpolationMode": 0, // Sets type-level interpolation.
  "ExtrapolationMode": 0, // Sets type-level extrapolation.
  "Properties": [
    {
      "Id": "Time",
      "SdsType": { "SdsTypeCode": 16 },
      "IsKey": true
    }
  ]
}
```

### [Stream payload](#tab/stream-payload)

```jsonc
{
  "Id": "temperature-stream",
  "TypeId": "MyType",
  "InterpolationMode": 1, // Sets stream-level interpolation override.
  "ExtrapolationMode": 3, // Sets stream-level extrapolation override.
  "PropertyOverrides": [
    {
      "SdsTypePropertyId": "Temperature",
      "InterpolationMode": 1 // Sets per-property interpolation override.
    }
  ]
}
```

***

### Type-level settings

Applying interpolation and extrapolation at the type level establishes default behavior for streams created from that type. Those streams inherit the type-level settings unless stream-level values are explicitly set.

Set defaults on the type using these property paths:

- `InterpolationMode` (top-level field in the type payload)
- `ExtrapolationMode` (top-level field in the type payload)

These are baseline settings for streams that use the type.

In this type payload, edit the top-level `InterpolationMode` and `ExtrapolationMode` fields to set defaults for all streams that use this type. Streams inherit these type-level values when stream-level `InterpolationMode` or `ExtrapolationMode` is null or omitted.

```jsonc
{
  "Id": "MyType",
  "SdsTypeCode": 1,
  "InterpolationMode": 0, // Type-level interpolation default.
  "ExtrapolationMode": 0, // Type-level extrapolation default.
  "Properties": [
    {
      "Id": "Time",
      "SdsType": { "SdsTypeCode": 16 },
      "IsKey": true
    },
    {
      "Id": "Temperature",
      "SdsType": { "SdsTypeCode": 14 },
      "IsKey": false
    }
  ]
}
```

For enum values and mode behavior, see [InterpolationMode](#interpolationmode) and [ExtrapolationMode](#extrapolationmode). For detailed read-time behavior by mode, see [Interpolation](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation).

### Type-property interpolation setting

Set interpolation on a non-index type property using this property path: `Properties[].InterpolationMode`.

Use this when one non-index property should interpolate differently from the type-level interpolation setting.

This type payload example shows a non-index property using `Properties[].InterpolationMode` to apply a property-level interpolation setting that differs from the type-level default.

```jsonc
{
  "Id": "MyType", // Type identifier.
  "SdsTypeCode": 1,
  "InterpolationMode": 0, // Type-level default still applies unless a property overrides it.
  "Properties": [
    {
      "Id": "Time",
      "SdsType": { "SdsTypeCode": 16 },
      "IsKey": true // Index property. Do not set property-level InterpolationMode.
    },
    {
      "Id": "Temperature",
      "SdsType": { "SdsTypeCode": 14 },
      "IsKey": false,
      "InterpolationMode": 1 // Sets a property-level interpolation override.
    },
    {
      "Id": "Pressure",
      "SdsType": { "SdsTypeCode": 14 },
      "IsKey": false
      // Leaves InterpolationMode unset (or null) to inherit from the type-level setting.
    }
  ]
}
```

### Stream-level settings

Applying interpolation and extrapolation at the stream level overrides the corresponding type-level defaults for that stream.

Set stream overrides using these property paths:

- `InterpolationMode` (top-level field in the stream payload)
- `ExtrapolationMode` (top-level field in the stream payload)

Use these when one stream should behave differently from the type defaults.

In this stream payload, edit top-level stream fields to override the type defaults for this specific stream.

```jsonc
{
  "Id": "temperature-stream", // Stream identifier.
  "TypeId": "MyType", // References the stream's type.
  "InterpolationMode": 1, // Sets a stream-level interpolation override.
  "ExtrapolationMode": 3, // Sets a stream-level extrapolation override.
  "Indexes": [
    {
      "SdsTypePropertyId": "Time"
    }
  ]
}
```

For enum values and mode behavior, see [InterpolationMode](#interpolationmode) and [ExtrapolationMode](#extrapolationmode). For detailed read-time behavior by mode, see [Interpolation](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation).

### Stream property interpolation overrides

Unlike stream-level settings, which apply one interpolation/extrapolation mode to the whole stream, property overrides let you target specific properties while leaving other properties on their existing settings. Use these when one property in a stream should use a different interpolation mode than the type-property default.

> [!NOTE]
> - Set per-property stream overrides using the `SdsStream.PropertyOverrides[].InterpolationMode` property path. `SdsStreamPropertyOverride` does not support `ExtrapolationMode`; configure extrapolation at type level or stream level. For stream-level extrapolation configuration, see [Stream-level settings](#stream-level-settings).
> - `SdsStreamPropertyOverride` also supports UOM overrides, but UOM behavior is documented separately. For more information, see [Units of measure and quantities](xref:sds-uom).

This stream payload example shows `PropertyOverrides[].InterpolationMode` applying an interpolation override to a specific property while leaving the stream-level defaults unchanged.

```jsonc
{
  "Id": "temperature-stream", // Stream identifier.
  "TypeId": "MyType", // References the stream's type.
  "InterpolationMode": 0,
  "ExtrapolationMode": 0,
  "PropertyOverrides": [
    {
      "SdsTypePropertyId": "Temperature",
      "InterpolationMode": 1 // Sets a per-property interpolation override for this stream.
    }
  ]
}
```

## Precedence and resolution

SDS resolves settings independently for interpolation and extrapolation:

- Non-null stream setting overrides type setting.
- Null stream setting inherits type setting.

For property interpolation:

- Non-null `PropertyOverrides[].InterpolationMode` overrides the corresponding `Properties[].InterpolationMode`.
- Null or absent property override retains the type-property setting.

Type and stream interpolation conflict outcome examples:

| Scenario | Type `InterpolationMode` | Stream `InterpolationMode` | Effective stream interpolation |
| --- | --- | --- | --- |
| Stream overrides type | `0` (Continuous) | `1` (StepwiseContinuousLeading) | `1` (StepwiseContinuousLeading) |
| Stream inherits type | `0` (Continuous) | _null_ | `0` (Continuous) |

Property override outcome examples:

| Scenario | Type `Properties[].InterpolationMode` (Temperature) | Stream `PropertyOverrides[].InterpolationMode` (Temperature) | Effective Temperature interpolation |
| --- | --- | --- | --- |
| Property override wins | `0` (Continuous) | `2` (StepwiseContinuousTrailing) | `2` (StepwiseContinuousTrailing) |
| Property inherits type-property | `2` (StepwiseContinuousTrailing) | _null_ | `2` (StepwiseContinuousTrailing) |

Constraint:

- A type-level interpolation mode of `Discrete` (`3`) cannot be overridden at property level.

## Resolved streams

A resolved stream combines stream and type information returned by resolved stream routes in [Streams API](xref:sds-streams).

Resolved stream responses expose effective interpolation and extrapolation settings in the `Type` object. The JSON response omits the stream-level settings and property overrides.

Example resolved stream response:

```jsonc
{
  "Id": "temperature-stream",
  "Resolved": true,
  "Type": {
    "Id": "MyType",
    "InterpolationMode": 1, // Effective interpolation in SdsResolvedType.
    "ExtrapolationMode": 3, // Effective extrapolation in SdsResolvedType.
    "Properties": [
      {
        "Id": "Temperature",
        "InterpolationMode": 1 // Effective property-level interpolation.
      }
    ]
  }
}
```

When documenting or troubleshooting effective behavior, interpret stream/type settings together with property overrides rather than in isolation.

## Enum reference

The following tables map each interpolation and extrapolation mode to its enum value in SDS payloads.
The images below illustrate interpolation and extrapolation behavior. The nullable interpolation examples show how behavior changes when the next stored value is null.

### InterpolationMode

| Value | Mode | Behavior |
| --- | --- | --- |
| `0` | Continuous (Default) | Calculates a value between the previous and next points. |
| `1` | StepwiseContinuousLeading | Reuses the previous point's value. |
| `2` | StepwiseContinuousTrailing | Reuses the next point's value. |
| `3` | Discrete | Returns stored events only when set on a stream; when set on a property, returns that property's default value. |
| `4` | ContinuousNullableLeading | For nullable data types, calculates a value; if either surrounding value is null, uses the previous value instead. |
| `5` | ContinuousNullableTrailing | For nullable data types, calculates a value; if either surrounding value is null, uses the next value instead. |

![Interpolation mode visual](../../_images/sds-interpolation-modes.svg)

#### Continuous interpolation by property type

The following table describes how **Continuous** (or **Default**) interpolation behaves for properties at an index between stored points at read-time.

| Property Type | Result between stored points | Notes |
| --- | --- | --- |
| Numeric types | Interpolated<sup>1</sup> | Integer types are rounded as needed. |
| Time-related types | Interpolated | `DateTime`, `DateTimeOffset`, `TimeSpan`. |
| Nullable types | Interpolated<sup>2</sup> | Applies to nullable property types that support interpolation, including numeric, Boolean, character, and time-related types. |
| Array and list types | Default value |  |
| String type | Default value |  |
| Boolean type | Value of nearest index |  |
| Enumeration types | Enum value at `0` | This may correspond to a defined enum value. |
| GUID | Default value |  |
| Version | Default value |  |
| IDictionary or IEnumerable | Default value | Dictionary, array, list, and similar collection types. |
| Empty type code with a reference ID | Behavior of the referenced type | The ID must resolve to an existing type. |
| Object-valued property | Not interpolated as an object value |  |

<sup>1</sup>Extreme values (for example `Decimal.MaxValue`) can cause interpolation to fail with a BadRequest exception.
<sup>2</sup>For `Continuous`, nullable types are interpolated like non-nullable types when both surrounding values are non-null. If either surrounding value is null, the interpolated result is null.

### ExtrapolationMode

| Value | Mode | Behavior |
| --- | --- | --- |
| `0` | All | Allows values outside the stored range at both ends. |
| `1` | None | Does not allow values outside the stored range. |
| `2` | Forward | Allows values only after the last stored point. |
| `3` | Backward | Allows values only before the first stored point. |

![Extrapolation mode visual](../../_images/sds-extrapolation-modes.svg)
