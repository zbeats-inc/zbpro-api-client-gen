

# ReportObjectsResponse

Report objects in JSON format

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**version** | **String** | Schema version of the report objects JSON |  [optional] |
|**patientID** | **Long** | Patient ID |  [optional] |
|**patientToken** | **String** | Patient Token |  [optional] |
|**results** | **String** | Report results summary |  [optional] |
|**isNoisyECGData** | **Boolean** | Indicates whether the ECG data is noisy |  [optional] |
|**orderingPhysician** | **String** | Ordering physician name |  [optional] |
|**events** | [**ReportEventsPrint**](ReportEventsPrint.md) | Report events for printing |  [optional] |
|**reportTemplate** | [**ReportTemplate**](ReportTemplate.md) | Report template configuration |  [optional] |
|**reportTemplateId** | **Long** | Report template ID |  [optional] |
|**cgOrgID** | **Long** | Clinical group ID |  [optional] |
|**templateId** | **Long** | Template ID |  [optional] |
|**sgOrgID** | **Long** | Service group ID |  [optional] |
|**timeZone** | **String** | Time zone |  [optional] |
|**medication** | **String** | Patient medication information |  [optional] |
|**recordToken** | **String** | Record Token |  [optional] |
|**indications** | **String** | Clinical indications for the recording |  [optional] |
|**sgOrgName** | **String** | Service group organization name |  [optional] |
|**lastName** | **String** | Patient last name |  [optional] |
|**firstName** | **String** | Patient first name |  [optional] |
|**MRN** | **String** | Medical Record Number |  [optional] |
|**gender** | **String** | Patient gender |  [optional] |
|**birthDate** | **String** | Patient birth date |  [optional] |
|**clinicalFindings** | **String** | Clinical findings from the ECG analysis |  [optional] |
|**finalInterpretation** | **String** | Final interpretation of the ECG report |  [optional] |
|**deviceSerialNumber** | **String** | Device serial number |  [optional] |
|**pacemaker** | **Integer** | Pacemaker indicator |  [optional] |
|**cgOrgName** | **String** | Clinical group organization name |  [optional] |
|**technician** | **String** | Technician name |  [optional] |
|**deptInfo** | **String** | Department information |  [optional] |
|**ecgStrip** | [**List&lt;ReportHasEvents&gt;**](ReportHasEvents.md) | ECG strip events for the report |  [optional] |
|**reportMetrics** | **Map&lt;String, String&gt;** | Report metrics mapped by metric type |  [optional] |
|**displayCharts** | **String** | Display charts configuration |  [optional] |
|**isShowBeatHourTable** | **Boolean** | Whether to show the beat-per-hour summary table |  [optional] |
|**isShowHRDensityPlot** | **Boolean** | Whether to show HR density plot |  [optional] |
|**reportPlotHRRange** | **String** | Heart rate plot range as comma-separated string, e.g. \&quot;25,150\&quot; |  [optional] |
|**reportPlotHRRangeArray** | **List&lt;Long&gt;** | Heart rate plot range array, e.g. [25, 150] |  [optional] |
|**heartRateHourlyBurden** | **Object** | Hourly heart rate by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {CountOfRRIntervals, SumOfRRIntervals, MinHR, AverageHR, MaxHR}} |  [optional] |
|**afHourlyBurden** | **Object** | Hourly AF burden by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {CountOfEpisodes, HourlyBurden, StartTimestamp, StopTimestamp, TotalAnalysisDurationOfThisHour, TotalDuration}} |  [optional] |
|**svEHourlyBurden** | **Object** | Hourly SVE burden by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {EctopicBeats, HourlyBurden, StartTimestamp, StopTimestamp, TotalBeats}} |  [optional] |
|**veHourlyBurden** | **Object** | Hourly VE burden by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {EctopicBeats, HourlyBurden, StartTimestamp, StopTimestamp, TotalBeats}} |  [optional] |
|**totalBeats** | **Long** | Total beats in the recording |  [optional] |
|**tachyBeats** | **Long** | Number of tachycardic beats |  [optional] |
|**bradyBeats** | **Long** | Number of bradycardic beats |  [optional] |
|**hrDensityPlot** | **Object** | Heart rate density plot: [[timestamp, heartRate], ...] or the compact int32-delta-bpm-v1 encoded object |  [optional] |
|**ecgStrips** | [**List&lt;EcgStrip&gt;**](EcgStrip.md) | ECG strips for the report |  [optional] |
|**summaryEcgStrips** | [**List&lt;SummaryEcgStrip&gt;**](SummaryEcgStrip.md) | Summary ECG strips for report summary |  [optional] |
|**summaryImageList** | [**List&lt;SummaryImage&gt;**](SummaryImage.md) | Summary images associated with the report |  [optional] |
|**patientAge** | **Integer** | Patient age calculated from birth date and record start time |  [optional] |



