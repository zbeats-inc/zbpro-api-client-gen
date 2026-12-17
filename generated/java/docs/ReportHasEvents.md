

# ReportHasEvents

ECG event information included in a report.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Long** | Report event ID |  [optional] |
|**recordId** | **Long** | Record ID |  [optional] |
|**startTimestamp** | **OffsetDateTime** | Start timestamp of the event |  [optional] |
|**beatTimestamp** | **Long** | Exact timestamp of the reported beat |  [optional] |
|**eventStartTimeStamp** | **OffsetDateTime** | Event start timestamp |  [optional] |
|**plotStartTimestamp** | **OffsetDateTime** | Plot start timestamp |  [optional] |
|**duration** | **Integer** | Duration of this ReportHasEvents in milliseconds. Default: 10,000ms. |  [optional] |
|**highlightStartTimestamp** | **OffsetDateTime** | Highlighted segment start timestamp |  [optional] |
|**highlightDuration** | **Integer** | Highlighted segment duration in milliseconds |  [optional] |
|**eventTypeId** | **Long** | Event type ID |  [optional] |
|**eventName** | **String** | Event name |  [optional] |
|**morphologyImageContent** | **String** | Morphology image content |  [optional] |
|**image** | **String** | Image data |  [optional] |
|**summaryImage** | **String** | Summary image data |  [optional] |
|**activities** | **String** | Activities during the event |  [optional] |
|**symptoms** | **String** | Symptoms during the event |  [optional] |
|**stripTitle** | **String** | Strip title |  [optional] |
|**comments** | **String** | Comments about the event |  [optional] |
|**majorChannel** | **String** | Major channel for ECG display |  [optional] |
|**refChannel** | **String** | Reference channel for ECG display |  [optional] |
|**clusterCount** | **Integer** | Cluster count |  [optional] |
|**amplitudeGain** | **Float** | Amplitude gain setting |  [optional] |
|**paperSpeed** | **Float** | Paper speed in mm/s |  [optional] |
|**notes** | **String** | Additional notes |  [optional] |
|**HR** | **Integer** | Heart rate during the event |  [optional] |
|**stripType** | **Integer** | Strip type |  [optional] |
|**displayEventTypeIds** | **String** | Display event type IDs |  [optional] |
|**label** | **String** | Event label |  [optional] |
|**displayEventTypeNames** | **List&lt;String&gt;** | Display event type names |  [optional] |
|**recordHasEventsId** | **Long** | Record has events ID |  [optional] |
|**morphologyId** | **Integer** | Morphology ID |  [optional] |
|**isShowSummary** | **Boolean** | Show summary flag |  [optional] |
|**isShowLorenzPlot** | **Boolean** | Show Lorenz plot flag |  [optional] |
|**isShowDensityPlot** | **Boolean** | Show density plot flag |  [optional] |
|**imageCreateDate** | **OffsetDateTime** | Image creation date |  [optional] |
|**sort** | **Integer** | Sort order |  [optional] |
|**color** | **String** | Color for display |  [optional] |
|**stripImageBase64** | **String** | Strip image in Base64 encoding |  [optional] |
|**stripImageMimeType** | **String** | Strip image MIME type |  [optional] |
|**stripImageSize** | **Integer** | Strip image size in bytes |  [optional] |



