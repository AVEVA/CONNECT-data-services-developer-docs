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

Use stream-level `InterpolationMode` and `ExtrapolationMode` when a stream should behave differently from type defaults.

For interpolation and extrapolation concepts, precedence, enum values, and resolved-stream interpretation, see [Interpolation and extrapolation configuration](xref:sds-interpolation-extrapolation).

For stream payload examples, see [Stream-level settings](xref:sds-interpolation-extrapolation#stream-level-settings). For read-time behavior tables, see [Interpolation](xref:sdsReadingData#interpolation) and [Extrapolation](xref:sdsReadingData#extrapolation).

## SdsStreamPropertyOverride

Each `SdsStreamPropertyOverride` applies stream-specific overrides to one type property, identified by `SdsTypePropertyId`, without changing the type definition. Its supported override fields are `InterpolationMode` and `Uom`.

The `SdsStreamPropertyOverride` object has the following structure:

| Property | Type | Optionality | Details |
| --- | --- | --- | --- |
| SdsTypePropertyId | String | Required | SdsTypeProperty identifier. |
| InterpolationMode | SdsInterpolationMode | Optional | Interpolation setting. Default is null. |
| Uom | String | Optional | Unit of measure. |

### Overriding interpolation and extrapolation

For precedence and constraints (null inheritance, non-null overrides, and `Discrete` behavior), see [Interpolation and extrapolation configuration](xref:sds-interpolation-extrapolation#precedence-and-resolution).

For stream-level override payload examples (property interpolation override, UOM override, and stream extrapolation), see [Stream property overrides](xref:sds-interpolation-extrapolation#stream-property-overrides).

### Overriding UOM

A non-empty `Uom` replaces the type property's UOM for this stream. If the override is omitted, null, or empty, the type property's existing UOM is retained. You can override the UOM for any property defined by the stream type, including primary and secondary indexes. For more information about type-property UOM, see [SdsTypeProperty](xref:sds-sdstypes-props#sdstypeproperty).

For UOM override payload examples, see [Stream property overrides](xref:sds-interpolation-extrapolation#stream-property-overrides).

For more information about type-property interpolation, see [SdsTypeProperty](xref:sds-sdstypes-props#sdstypeproperty).
