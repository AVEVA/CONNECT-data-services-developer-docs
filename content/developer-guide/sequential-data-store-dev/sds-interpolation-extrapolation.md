---
uid: sds-interpolation-extrapolation
---

# Interpolation and extrapolation

Interpolation and extrapolation settings control how SDS responds when a requested index does not match a stored data point.

- **Interpolation** controls behavior between stored points.
- **Extrapolation** controls behavior before the first or after the last stored point.

For read-time behavior tables and examples, see [Read data](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation).

> [!NOTE]
> The JSON payload examples in this topic are abbreviated for brevity and focus on interpolation and extrapolation settings. For complete request body details, see the [Types API](xref:sds-types) and [Streams API](xref:sds-streams).

## Where to configure settings

Configure interpolation and extrapolation settings when creating or updating types and streams in JSON payloads:

### [Type payload](#tab/type-payload)

This request body defines a weather station type with a timestamp key and one measured property. The stream examples use the ID returned when the type is created.

All streams created from this type inherit its modes unless stream-level values are specified.

```jsonc
{
  "SdsTypeCode": 1, // Object.
  "InterpolationMode": 1, // StepwiseContinuousLeading.
  "ExtrapolationMode": 1, // None.
  "Properties": [
    {
      "Id": "Timestamp",
      "SdsType": { "SdsTypeCode": 16 }, // DateTime.
      "IsKey": true
    },
    {
      "Id": "AirTemperature",
      "SdsType": { "SdsTypeCode": 14 }, // Double.
      "IsKey": false
    }
  ]
}
```

### [Stream payload](#tab/stream-payload)

Non-null stream-level modes supersede the corresponding type-level modes. Null or omitted values inherit the type-level modes.

```jsonc
{
  "Name": "Weather Station test stream",
  "TypeId": "438a8b5e-b301-469f-917e-1ed61942553e", // ID returned when the type was created.
  "InterpolationMode": 2, // Overrides StepwiseContinuousLeading with StepwiseContinuousTrailing.
  "ExtrapolationMode": 0, // Overrides None with All.
  "PropertyOverrides": []
}
```

***

### Type-level settings

Applying interpolation and extrapolation at the type level establishes default behavior for streams created from that type. Those streams inherit the type-level settings unless stream-level values are explicitly set.

Set defaults on the type using these property paths:

- `InterpolationMode` (top-level field in the type payload)
- `ExtrapolationMode` (top-level field in the type payload)

These are baseline settings for streams that use the type.

The JSON payload below shows the type-level `InterpolationMode` and `ExtrapolationMode` defaults. Streams inherit these values when the corresponding stream-level settings are null or omitted.

```jsonc
{
  "SdsTypeCode": 1, // Object.
  "InterpolationMode": 1, // StepwiseContinuousLeading.
  "ExtrapolationMode": 1, // None.
  "Properties": [
    {
      "Id": "Timestamp",
      "SdsType": { "SdsTypeCode": 16 }, // DateTime.
      "IsKey": true
    },
    {
      "Id": "AirTemperature",
      "SdsType": { "SdsTypeCode": 14 }, // Double.
      "IsKey": false
    }
  ]
}
```

- For enum values and mode behavior, see [InterpolationMode](#interpolationmode) and [ExtrapolationMode](#extrapolationmode) in this topic.
- For detailed read-time behavior, see [Interpolation](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation) in [Read data](xref:sdsReadingData).

### Type-property interpolation setting

Set interpolation on a non-index type property using this property path: `Properties[].InterpolationMode`.

Use this when one non-index property should interpolate differently from the type-level interpolation setting.

This alternative weather station type payload uses `Properties[].InterpolationMode` to apply a property-level interpolation setting that differs from the type-level default. It illustrates a different type definition from the one created above.

```jsonc
{
  "SdsTypeCode": 1, // Object.
  "InterpolationMode": 1, // StepwiseContinuousLeading.
  "ExtrapolationMode": 1, // None.
  "Properties": [
    {
      "Id": "Timestamp",
      "SdsType": { "SdsTypeCode": 16 }, // DateTime.
      "IsKey": true // Index property. Do not set property-level InterpolationMode.
    },
    {
      "Id": "AirTemperature",
      "SdsType": { "SdsTypeCode": 14 }, // Double.
      "IsKey": false,
      "InterpolationMode": 2 // Overrides StepwiseContinuousLeading with StepwiseContinuousTrailing.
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

The JSON payload below sets stream-level `InterpolationMode` and `ExtrapolationMode` values that supersede the corresponding type-level values from the previous example.

```jsonc
{
  "Name": "Weather Station test stream",
  "TypeId": "438a8b5e-b301-469f-917e-1ed61942553e", // ID returned when the type was created.
  "InterpolationMode": 2, // Overrides StepwiseContinuousLeading with StepwiseContinuousTrailing.
  "ExtrapolationMode": 0, // Overrides None with All.
  "PropertyOverrides": []
}
```

- For enum values and mode behavior, see [InterpolationMode](#interpolationmode) and [ExtrapolationMode](#extrapolationmode) in this topic.
- For detailed read-time behavior, see [Interpolation](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation) in [Read data](xref:sdsReadingData).

### Stream property interpolation overrides

Unlike stream-level settings, which apply one interpolation/extrapolation mode to the whole stream, property overrides let you target specific properties while leaving other properties on their existing settings. Use these when one property in a stream should use a different interpolation mode than the type-property default.

> [!NOTE]
> - Set per-property stream overrides using the `SdsStream.PropertyOverrides[].InterpolationMode` property path. `SdsStreamPropertyOverride` does not support `ExtrapolationMode`; configure extrapolation at type level or stream level. For stream-level extrapolation configuration, see [Stream-level settings](#stream-level-settings).
> - `SdsStreamPropertyOverride` also supports UOM overrides, but UOM behavior is documented separately. For more information, see [Units of measure and quantities](xref:sds-uom).

This variation of the stream payload uses `PropertyOverrides[].InterpolationMode` to override interpolation for `AirTemperature` while leaving the stream-level settings unchanged.

```jsonc
{
  "Id": "482f3496-2578-4bb1-9901-5c96854b4d98",
  "Name": "Weather Station test stream",
  "Description": "Weather observations from the Weather Station type.",
  "TypeId": "438a8b5e-b301-469f-917e-1ed61942553e", // ID returned when the type was created.
  "Indexes": null,
  "InterpolationMode": 2, // StepwiseContinuousTrailing.
  "ExtrapolationMode": 0, // All.
  "PropertyOverrides": [
    {
      "SdsTypePropertyId": "AirTemperature",
      "InterpolationMode": 0 // Uses Continuous interpolation for this property.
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
| Stream overrides type | `1` (StepwiseContinuousLeading) | `2` (StepwiseContinuousTrailing) | `2` (StepwiseContinuousTrailing) |
| Stream inherits type | `1` (StepwiseContinuousLeading) | _null_ | `1` (StepwiseContinuousLeading) |

Property override outcome examples:

| Scenario | Type `Properties[].InterpolationMode` (AirTemperature) | Stream `PropertyOverrides[].InterpolationMode` (AirTemperature) | Effective AirTemperature interpolation |
| --- | --- | --- | --- |
| Property override wins | `2` (StepwiseContinuousTrailing) | `0` (Continuous) | `0` (Continuous) |
| Property inherits type-property | `2` (StepwiseContinuousTrailing) | _null_ | `2` (StepwiseContinuousTrailing) |

Constraint:

- A type-level interpolation mode of `Discrete` (`3`) cannot be overridden at property level.

## View effective interpolation and extrapolation settings

To view the effective interpolation and extrapolation settings for a stream, use [Get Resolved Stream](xref:sds-streams#get-resolved-stream).

This endpoint returns a resolved stream, which combines the stream's definition with its type information and shows the settings after type and stream overrides are applied.

```text
GET /api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Resolved
```

Provide the tenant, namespace, and stream IDs in the request URI. This endpoint does not require a request body.

Resolved stream responses expose effective interpolation and extrapolation settings in the `Type` object. The JSON response omits the stream-level settings and property overrides.

The resolved stream response below is truncated for brevity and shows the applied interpolation and extrapolation settings for the stream and property override above:

```jsonc
{
  "Id": "482f3496-2578-4bb1-9901-5c96854b4d98",
  "Name": "Weather Station test stream",
  "Description": "Weather observations from the Weather Station type.",
  "CreatedDate": "2026-12-11T23:18:15.6791661Z",
  "ModifiedDate": "2026-12-11T23:31:48.9075609Z",
  "Resolved": true,
  "Type": {
    "Properties": [
      // ...
      {
        "Id": "AirTemperature",
        "InterpolationMode": "Continuous" // Effective property-level interpolation.
        // ...
      }
    ],
    "ExtrapolationMode": "All", // Effective stream extrapolation.
    "InterpolationMode": "StepwiseContinuousTrailing" // Effective stream interpolation.
    // ...
  }
  // ...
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
