

# SummaryEcgStrip

Summary information for an ECG strip used in reports

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Long** | Unique identifier for the ECG strip |  [optional] |
|**startTimestamp** | **Long** | Start timestamp of the strip (epoch millis) |  [optional] |
|**eventStartTimeStamp** | **Long** | Event start timestamp (epoch millis) |  [optional] |
|**plotStartTimestamp** | **Long** | Plot start timestamp (epoch millis) |  [optional] |
|**duration** | **Long** | Duration of the event in milliseconds |  [optional] |
|**eventName** | **String** | Event name/category |  [optional] |
|**activities** | **String** | Related activities notes |  [optional] |
|**symptoms** | **String** | Patient reported symptoms |  [optional] |
|**stripTitle** | **String** | Title of the strip shown in reports |  [optional] |
|**comments** | **String** | Additional comments for the strip |  [optional] |
|**majorChannel** | **String** | Primary ECG channel for the strip |  [optional] |
|**clusterCount** | **Integer** | Cluster count associated with this strip |  [optional] |
|**notes** | **String** | Notes for the strip |  [optional] |
|**HR** | **Integer** | Heart rate at the event (bpm) |  [optional] |
|**label** | **String** | Label for the strip (e.g., onset) |  [optional] |
|**isShowSummary** | **Boolean** | Whether to show summary for this strip |  [optional] |
|**isShowLorenzPlot** | **Boolean** | Whether to show Lorenz plot for this strip |  [optional] |
|**isShowDensityPlot** | **Boolean** | Whether to show density plot for this strip |  [optional] |
|**sort** | **Integer** | Sort order of the strip |  [optional] |
|**stripDuration** | **Long** | Duration of the displayed strip segment |  [optional] |
|**category** | **String** | Category of the strip |  [optional] |
|**rightAnnotation** | **List&lt;String&gt;** | Right side annotations for the strip |  [optional] |
|**leftAnnotation** | **List&lt;String&gt;** | Left side annotations for the strip |  [optional] |



