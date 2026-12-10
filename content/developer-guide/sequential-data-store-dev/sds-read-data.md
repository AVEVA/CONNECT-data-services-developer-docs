---
uid: sdsReadingData
---

# Read data

.NET and the Sequential Data Store (SDS) REST APIs provide programmatic access to read and write data. This topic identifies and describes the APIs used to read [SdsStreams](xref:sdsStreams) data. Results are affected by [SdsTypes](xref:sdsTypes), [SdsStreamViews](xref:sdsStreamViews), [filter expressions](xref:sdsFilterExpressionsValues), and [table format](xref:sdsTableFormat).

If you are working in a .NET environment, convenient SDS Client Libraries are available. The `ISdsDataService` interface, which is accessed using the `SdsService.GetDataService()` helper, defines the functions that are available.

## Reading data from streams

While SDS provides robust data storage, it performs best if you follow certain guidelines listed in the following subheadings.

### Maximum limit for data points in read data calls

The Read data API is limited to accessing fewer than 2,500,000 data points per request. This limit includes data points that are accessed but not returned, such as data points that are filtered out of the response. An error message is returned when the maximum limit is reached. This maximum limit applies to [List Values](xref:sds-stream-data#list-values), [List Summaries](xref:sds-stream-data#list-summaries), [List Sampled Values](xref:sds-stream-data#list-sampled-values).

```json
400 bad request error
{
    "Error": "The request is not valid.",
    "Reason": "Exceeded the maximum return count of 2500000 data points.",
    "Resolution": "Reduce query size and resubmit the request."
}
```

### Increase the Request-Timeout in the header

Read calls with a large amount of data may require more time than the default 30 second timeout. If the gateway responds with `408 - Operation timed out error`, increase the Request-Timeout in the header to five minutes.

If multiple calls return `408 - Operation timed out error`, even after increasing the timeout limit to five minutes, do one of the following:

- Reduce the range in the request calls of this type
- Retry with an exponential back-off policy

### Maximum data read response

Responses are limited to 2<sup>31</sup> bytes. The number of bytes written during response serialization cannot exceed that value. An error message suggesting a smaller read request is returned when the response limit is reached.

**400 bad request error**

```json
{
    "Error": "Failed to serialize response.",
    "Reason": "The response size might be too large.",
    "Resolution": "Try again with a smaller read request."
}
```

### Compression

Include `Accept-Encoding: gzip, deflate` in the HTTP header. This header enables compression. For more information, see [Compression](xref:sdsCompression#supported-compression-schemes).

### Use available read data APIs

Depending on the scenario, there are different read data APIs available. They return an overview of the data points instead of reading all data points at once. These APIs provide a good high-level view of the data points without displaying them all at the same time:

- [List Values](xref:sds-stream-data#list-values) with filters
- [List Summaries](xref:sds-stream-data#list-summaries)
- [List Sampled Values](xref:sds-stream-data#list-sampled-values)

## Single stream reads

The following methods for reading a single data point are available:

- [Get First Value](xref:sds-stream-data#get-first-value) returns the first data point in the stream.
- [Get Last Value](xref:sds-stream-data#get-last-value) returns the last data point in the stream.

In addition, the following methods support reading multiple data points:

- [List Values](xref:sds-stream-data#list-values) retrieves a collection of stored data points based on the request parameters.
- [List Interpolated Values](xref:sds-stream-data#list-interpolated-values) retrieves a collection of stored or calculated data points based on the request parameters.
- [List Summaries](xref:sds-stream-data#list-summaries) retrieves a collection of evenly spaced summary intervals based on a count and specified start and end indexes.
- [List Sampled Values](xref:sds-stream-data#list-sampled-values) retrieves a collection of sampled data based on the request parameters.

## Bulk reads

SDS allows you to read from multiple streams in a single request, retrieving data points across those streams and joining the results based on your specified parameters. For more information, see [Stream Bulk Data](xref:streams-bulk).

> [!NOTE]
> During bulk reads, the [maximum limit for data points in read data calls](#maximum-limit-for-data-points-in-read-data-calls) of 2,500,000 is applicable to each stream included in the read, not the entire request.

## Response format

Supported response formats include JSON, verbose JSON, and SDS. For more information on response formats, see [Response format](xref:osisoftCloudServices#response-format).

## Indexes and reading data

Most read operations take at least one index as a parameter. Indexes may be specified as strings, or using the SDS Client libraries, the index may be passed as-is to read methods that take the index type as a generic argument. For more information, see [Indexes](xref:sdsIndexes). For information on compound indexes, see [Compound indexes](xref:sdsIndexes#compound-indexes).

## Read characteristics

When data is requested at an index for which no stored data point exists, the read characteristics determine whether the result is an error, no data point, an interpolated data point, or an extrapolated data point. The combination of the type of the index and the interpolation and extrapolation modes of the SdsType and the SdsStream determine the read characteristics. For configuration surfaces and precedence, see [Interpolation and extrapolation configuration](xref:sds-interpolation-extrapolation).

> [!NOTE]
> Use the ISO 8601 representation of dates and times in SDS. For example, `2020-02-20T08:30:00-08:00` represents February 20, 2020 at 8:30 AM PST. SDS returns timestamps in different formats based on the set property. For the `DateTime` property, timestamps are returned in UTC. For the `DateTimeOffset` property, timestamps are returned in local time.

## Interpolation

Interpolation determines how a stream behaves when queried for an index between two stored data points. `InterpolationMode` controls how SDS constructs the returned point.

For interpolation details, see:

- [InterpolationMode](xref:sds-interpolation-extrapolation#interpolationmode)

    Enum values and mode behavior between stored points.

- [Continuous interpolation by property type](xref:sds-interpolation-extrapolation#continuous-interpolation-by-property-type)

    Type-specific results and edge cases for continuous interpolation.

- [Where to configure settings](xref:sds-interpolation-extrapolation#where-to-configure-settings)
	
    Type, stream, and property payload fields that control interpolation and extrapolation.

- [Precedence and resolution](xref:sds-interpolation-extrapolation#precedence-and-resolution)
	
    How SDS resolves conflicts between type, stream, and property settings.

## Extrapolation

Extrapolation defines how a stream responds to requests with indexes that precede or follow all data in the stream. ExtrapolationMode determines whether extrapolation occurs and at which end of the data.

For extrapolation details, see:

- [ExtrapolationMode](xref:sds-interpolation-extrapolation#extrapolationmode)

    Enum values and behavior before the first or after the last stored point.

- [Where to configure settings](xref:sds-interpolation-extrapolation#where-to-configure-settings)
	    
    Type and stream payload fields that control extrapolation.

- [Precedence and resolution](xref:sds-interpolation-extrapolation#precedence-and-resolution)

    How SDS chooses effective extrapolation when settings differ by level.

For additional information about the effect of read characteristics, see the documentation on the read method you are using in <xref:sds-stream-data>.

## Filter expressions

You can apply filter expressions to any read operation that returns multiple data points, including Get Values, Get Range Values, Get Window Values, and Get Intervals. The filter expression is applied to the collection, conditionally filtering out data points that do not meet the filter conditions.

For more information, see <xref:sdsFilterExpressionsValues>.

## Table format

Results of a query can be organized into tables by directing the form parameter to return a table. Two forms of table are available: table and header table.

When the form parameter is specified as table, `?form=table`, data points are returned in row-column form. Results include a collection named `Columns` that lists column name and type and a collection named `Rows` containing a collection of rows matching the order of the columns.

Specifying a form of type `table-headers`, `?form=tableh`, results in a collection where the rows collection contains a column header list.

For more information, see [Table format](xref:sdsTableFormat).

## SdsBoundaryType

The `SdsBoundaryType` enum defines how data on the boundary of queries is handled: around the start index for range value queries, and around the start and end index for window values. The following values are valid for `SdsBoundaryType`:

| Boundary | Enumeration value | Operation |
| --- | --- | --- |
| Exact | 0 | Results include the data point at the specified index boundary if a stored data point exists at that index. |
| Inside | 1 | Results include only data points within the index boundaries. |
| Outside | 2 | Results include up to one data point that falls immediately outside of the specified index boundary. |
| ExactOrCalculated | 3 | Results include the data point at the specified index boundary. If no stored data point exists at that index, one is calculated based on the index type and interpolation and extrapolation settings. |

## SdsSearchMode

The `SdsSearchMode` enum defines search behavior when seeking a stored data point near a specified index. The following are valid values for `SdsSearchMode`:

| Mode | Enumeration value | Operation |
| --- | --- | --- |
| Exact | 0 | If a stored data point exists at the specified index, that data point is returned. Otherwise no data point is returned. |
| ExactOrNext | 1 | If a stored data point exists at the specified index, that data point is returned. Otherwise the next data point in the stream is returned. |
| Next | 2 | Returns the stored data point after the specified index. |
| ExactOrPrevious | 3 | If a stored data point exists at the specified index, that data point is returned. Otherwise the previous data point in the stream is returned. |
| Previous | 4 | Returns the stored data point before the specified index. |

## Transforming data

SDS provides the ability to transform data upon reads. The supported data transformations are:

- [Reading with SdsStreamViews](#reading-with-sdsstreamviews): Changing the shape of the returned data.
- [Unit of Measure Conversions](#unit-conversion-of-data): Converting the unit of measure of the data.

Data transformations are supported for all single stream reads, but transformations have specific endpoints. The following are the base URIs for the transformation endpoints:

```text
api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform/First

api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform/Last

api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform

api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform/Interpolated

api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform/Summaries

api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform/Sampled
```

### Reading with SdsStreamViews

When transforming data with an SdsStreamView, the data read is converted to the _target type_ specified in the SdsStreamView. For more information on working with stream views, see [Stream Views](xref:sdsStreamViews).

All stream view transformations are HTTP GET requests. Specify the stream view ID (`streamViewId={streamViewId}`) at the end of the transformation endpoint in the request as shown below. For example, the following request returns the first data point of the stream _transformed_ to the target type (per stream view definition specified by `streamViewId`):

```text
GET api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform/First?streamViewId={streamViewId}
```

All single-stream data reads support stream view transformations.

```text
# Get 100 data points from start index
GET api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform?startIndex={startIndex}&count=100&streamViewId={streamViewId}

# Get last data point
GET api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform/Last?streamViewId={streamViewId}
```

When data is requested with an SdsStreamView, the read characteristics defined by the _target type_ of the SdsStreamView determine what is returned. The read characteristics are discussed in the code samples.

### Unit conversion of data

SDS supports assigning [Units of Measure](xref:unitsOfMeasure) (UOM) to stream data. If stream data has UOM information associated, SDS supports reading data with unit conversions applied. On each read data request, unit conversions are specified by a user-defined collection of `SdsStreamPropertyOverride` objects in read requests. The `SdsStreamPropertyOverride` object has the following structure:

| Property | Type | Optionality | Details |
| --- | --- | --- | --- |
| SdsTypePropertyId | String | Required | Identifier for an SdsTypeProperty with a UOM assigned. |
| Uom | String | Required | Target unit of measure. |
| InterpolationMode | SdsInterpolationMode | N/A | Currently not supported in context of data reads. |

This assignment is supported in the .NET client libraries methods using overloads that accept a collection of `SdsStreamPropertyOverride` objects, and in the REST API using HTTP POST calls with a request body containing a collection of `SdsStreamPropertyOverride` objects.

All unit conversions are POST HTTP requests. The unit conversion transformation URI is as follows:

```text
POST api/v1/Tenants/{tenantId}/Namespaces/{namespaceId}/Streams/{streamId}/Data/Transform
```

**Request body**

The Request Body contains a collection of `SdsStreamPropertyOverride` objects.

The following code defines a `Simple Type` with one index, `Time`, and one additional property, `Measurement`. `Measurement` has an assigned unit of measure, meter.

```csharp
public class SimpleType
{
   [SdsMember(IsKey = true, Order = 0) ]
   public DateTime Time { get; set; }
   [SdsMember(Uom = "meter")]
   public Double Measurement { get; set; }
}
```

This type is assigned to a stream, and the example request body below requests SDS to convert the `Measurement` property of the returned data from meter to centimeter.

```json
[
  {
    "SdsTypePropertyId": "Measurement",
    "Uom": "centimeter"
  }
]
```

All single stream data reads with streams that have specified UOMs support UOM conversions.

---
