---
uid: sds-stream-properties
---

# Stream properties

The following table shows the required and optional stream fields. Fields not listed are reserved for internal SDS use.

| Property | Type | Optionality | Searchable | Details |
| --- | --- | --- | --- | --- |
| Id | String | Required | Yes | An identifier for referencing the stream. For identifier rules, see [Rules for the stream identifier](#rules-for-the-stream-identifier-sdsstreamid). |
| TypeId | String | Required | Yes | The SdsType identifier of the type to be used for this stream. |
| Name | String | Optional | Yes | Friendly name. |
| Description | String | Optional | Yes | Description text. |
| Indexes | IList\<SdsStreamIndex\> | Optional | No | Used to define secondary indexes for stream. For more information, see [Indexes](#indexes). |
| InterpolationMode | SdsInterpolationMode | Optional | No | Interpolation setting of the stream. Default is null. For more information, see [Interpolation and extrapolation](#interpolation-and-extrapolation). |
| ExtrapolationMode | SdsExtrapolationMode | Optional | No | Extrapolation setting of the stream. Default is null. |
| PropertyOverrides | IList\<SdsStreamPropertyOverride\> | Optional | No | Used to define unit of measure and interpolation mode overrides for a stream. For more information, see [SdsStreamPropertyOverride](#sdsstreampropertyoverride). |
| CreatedDate | DateTime | Set by server | No | Timestamp in ISO 8601 extended format and UTC time standard when the SdsStream was created. Cannot be modified by users. |
| ModifiedDate | DateTime | Set by server | No | Timestamp in ISO 8601 extended format and UTC time standard when the SdsStream was last modified. Cannot be modified by users. |
| [Tags](xref:sds-streams-tags)<sup>1</sup> | IList\<String\> | Optional | Yes | A list of tags denoting special attributes or categories. |
| [Metadata](xref:sds-streams-metadata)<sup>1</sup> | IDictionary\<String, String\> | Optional | Yes | A dictionary of string keys and associated string values. |

<sup>1</sup> You can access stream metadata and tags through Metadata API and Tags API respectively. Because stream metadata and tags are associated with SdsStream objects, you can use them as search criteria.

## Rules for the stream identifier (SdsStream.Id)

1. Is not case sensitive
2. Cannot just be whitespace
3. Cannot contain leading or trailing whitespace
4. Cannot contain forward slash ("/")
5. Can contain a maximum of 250 characters

## Indexes

While you define the primary index on the type, the stream is where you define secondary indexes. If the primary index defined on the type is a compound index, secondary indexes on the stream are allowed as long as that compound index does not have more than two properties. For more information on see [Compound ndexes](xref:sdsIndexes#compound-indexes).

<!-- Secondary indexes apply to a single property. In other words, there are no compound secondary indexes.-->

You can only use the SdsTypeCodes of type properties that can be ordered (`DateTime` or numbers, for example) as a secondary index.

## Interpolation and extrapolation

Interpolation and extrapolation modes let you read data at indexes that do not exactly match stored data points, such as when sampling a time series at regular intervals.

*Interpolation* determines how SDS calculates a data point when the requested index falls between two stored data points. *Extrapolation* determines whether and how SDS responds to a request for an index before the first or after the last stored data point.

Depending on the mode, SDS can calculate a value, reuse an existing nearby or boundary value, or return no point. Any value returned is a read-time result, not a new stored observation, and is not written back to the stream. For details about each mode, see [Interpolation](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation).

You can use the `InterpolationMode` and `ExtrapolationMode` settings to determine how a specific stream reads data. The stream's settings are nullable overrides of the corresponding type settings. SDS resolves each setting independently: a non-null stream setting takes precedence over the corresponding type setting, and a null stream setting inherits the type setting.

`InterpolationMode` and `ExtrapolationMode` are enum settings represented by numeric values in the type and stream JSON objects. The table maps each value to its mode:

| Setting | Enum value and mode |
| --- | --- |
| `InterpolationMode` | `0` (Continuous; also named Default) |
|  | `1` (StepwiseContinuousLeading) |
|  | `2` (StepwiseContinuousTrailing) |
|  | `3` (Discrete) |
|  | `4` (ContinuousNullableLeading) |
|  | `5` (ContinuousNullableTrailing) |
| `ExtrapolationMode` | `0` (All) |
|  | `1` (None) |
|  | `2` (Forward) |
|  | `3` (Backward) |

The following excerpts show a type and stream where the stream overrides both settings.

### [Type](#tab/type)

```json
{
  "Id": "type-1",
  "InterpolationMode": 0,
  "ExtrapolationMode": 0
}
```

### [Stream](#tab/stream)

```json
{
  "Id": "stream-1",
  "TypeId": "type-1",
  "InterpolationMode": 1,
  "ExtrapolationMode": 3
}
```
***

The first two rows below show these overrides. The last two rows show the result when the stream settings are null.

| Setting | Type setting | Stream setting | Effective setting on `SdsResolvedType` |
| --- | --- | --- | --- |
| `InterpolationMode` | `0` (Continuous) | `1` (StepwiseContinuousLeading) | `1` (StepwiseContinuousLeading) |
| `ExtrapolationMode` | `0` (All) | `3` (Backward) | `3` (Backward) |
| `InterpolationMode` | `0` (Continuous) | `null` | `0` (Continuous) |
| `ExtrapolationMode` | `0` (All) | `null` | `0` (All) |

The resolved stream response exposes the effective interpolation and extrapolation settings on its `Type` object (`SdsResolvedType`). These values reflect the stream settings when they are non-null, and otherwise the type settings. They are not returned as top-level stream settings in the resolved response.

For example, the stored type may have `InterpolationMode` `Continuous` and `ExtrapolationMode` `All`, while the stream overrides them with `StepwiseContinuousLeading` and `Backward`. The resolved response's `Type` object shows those effective values for the stream; it does not show the type's original values separately:

The inline comments below explain where the values originate; they are not part of the serialized response.

```jsonc
{
  "Id": "stream-1",
  "Resolved": true,
  "Type": {
    "Id": "type-1",
    "InterpolationMode": "StepwiseContinuousLeading", // From the stream; the type setting is Continuous.
    "ExtrapolationMode": "Backward" // From the stream; the type setting is All.
  }
}
```

## SdsStreamPropertyOverride

Each `SdsStreamPropertyOverride` applies stream-specific overrides to one type property, identified by `SdsTypePropertyId`, without changing the type definition. Its supported override fields are `InterpolationMode` and `Uom`.

The `SdsStreamPropertyOverride` object has the following structure:

| Property | Type | Optionality | Details |
| --- | --- | --- | --- |
| SdsTypePropertyId | String | Required | SdsTypeProperty identifier. |
| InterpolationMode | SdsInterpolationMode | Optional | Interpolation setting. Default is null. |
| Uom | String | Optional | Unit of measure. |

### Overriding interpolation and extrapolation

For a non-index property, a non-null `InterpolationMode` replaces the property's type-defined setting. If the override is omitted or null, the type property's existing value is retained; its interpolation setting may therefore remain null. A type-level `InterpolationMode` of `Discrete` cannot be overridden at any level. When `InterpolationMode` is `Discrete` and no data point exists at the requested index, SDS returns a null value for the entire data point.

Suppose the type defines `Timestamp` as the key and `Temperature` as a non-index property, with the type property's interpolation set to `Continuous` (`0`). The following type and stream excerpts show the stream overriding `Temperature` to `StepwiseContinuousLeading` (`1`).

#### [Type](#tab/property-type)

```json
{
  "Id": "TemperatureType",
  "SdsTypeCode": 1,
  "Properties": [
    {
      "Id": "Timestamp",
      "SdsType": {
        "SdsTypeCode": 16
      },
      "IsKey": true
    },
    {
      "Id": "Temperature",
      "SdsType": {
        "SdsTypeCode": 14
      },
      "IsKey": false,
      "InterpolationMode": 0
    }
  ]
}
```

#### [Stream override](#tab/property-stream)

This stream references `TemperatureType` and overrides the type-defined `Temperature` interpolation mode from `Continuous` (`0`) to `StepwiseContinuousLeading` (`1`).

```json
{
  "Id": "temperature-stream",
  "TypeId": "TemperatureType",
  "PropertyOverrides": [
    {
      "SdsTypePropertyId": "Temperature",
      "InterpolationMode": 1
    }
  ]
}
```

***

`SdsStreamPropertyOverride` does not support `ExtrapolationMode`; extrapolation applies to the whole stream, so set it on the stream or type. A conservative choice is `None` (`1`) when reads outside the stored range should return no data point. Choose `All`, `Forward`, or `Backward` when returning a boundary value outside the range is intentional. For example, this stream sets extrapolation to `None`:

```json
{
  "Id": "temperature-stream",
  "TypeId": "TemperatureType",
  "ExtrapolationMode": 1
}
```

### Overriding UOM

A non-empty `Uom` replaces the type property's UOM for this stream. If the override is omitted, null, or empty, the type property's existing UOM is retained. You can override the UOM for any property defined by the stream type, including primary and secondary indexes. For more information about type-property UOM, see [SdsTypeProperty](xref:sds-sdstypes-props#sdstypeproperty).

For example, if the type defines the `Distance` property's UOM as `m`, the stream can use `km`:

```json
{
  "PropertyOverrides": [
    {
      "SdsTypePropertyId": "Distance",
      "Uom": "km"
    }
  ]
}
```

For more information about type-property interpolation, see [SdsTypeProperty](xref:sds-sdstypes-props#sdstypeproperty).
