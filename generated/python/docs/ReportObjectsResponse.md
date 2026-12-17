# ReportObjectsResponse

Report objects in JSON format

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** | Schema version of the report objects JSON | [optional] 
**patient_id** | **int** | Patient ID | [optional] 
**patient_token** | **str** | Patient Token | [optional] 
**results** | **str** | Report results summary | [optional] 
**is_noisy_ecg_data** | **bool** | Indicates whether the ECG data is noisy | [optional] 
**ordering_physician** | **str** | Ordering physician name | [optional] 
**events** | [**ReportEventsPrint**](ReportEventsPrint.md) | Report events for printing | [optional] 
**report_template** | [**ReportTemplate**](ReportTemplate.md) | Report template configuration | [optional] 
**report_template_id** | **int** | Report template ID | [optional] 
**cg_org_id** | **int** | Clinical group ID | [optional] 
**template_id** | **int** | Template ID | [optional] 
**sg_org_id** | **int** | Service group ID | [optional] 
**time_zone** | **str** | Time zone | [optional] 
**medication** | **str** | Patient medication information | [optional] 
**record_token** | **str** | Record Token | [optional] 
**indications** | **str** | Clinical indications for the recording | [optional] 
**sg_org_name** | **str** | Service group organization name | [optional] 
**last_name** | **str** | Patient last name | [optional] 
**first_name** | **str** | Patient first name | [optional] 
**mrn** | **str** | Medical Record Number | [optional] 
**gender** | **str** | Patient gender | [optional] 
**birth_date** | **str** | Patient birth date | [optional] 
**clinical_findings** | **str** | Clinical findings from the ECG analysis | [optional] 
**final_interpretation** | **str** | Final interpretation of the ECG report | [optional] 
**device_serial_number** | **str** | Device serial number | [optional] 
**pacemaker** | **int** | Pacemaker indicator | [optional] 
**cg_org_name** | **str** | Clinical group organization name | [optional] 
**technician** | **str** | Technician name | [optional] 
**dept_info** | **str** | Department information | [optional] 
**ecg_strip** | [**List[ReportHasEvents]**](ReportHasEvents.md) | ECG strip events for the report | [optional] 
**report_metrics** | **Dict[str, str]** | Report metrics mapped by metric type | [optional] 
**display_charts** | **str** | Display charts configuration | [optional] 
**is_show_beat_hour_table** | **bool** | Whether to show the beat-per-hour summary table | [optional] 
**is_show_hr_density_plot** | **bool** | Whether to show HR density plot | [optional] 
**report_plot_hr_range** | **str** | Heart rate plot range as comma-separated string, e.g. \&quot;25,150\&quot; | [optional] 
**report_plot_hr_range_array** | **List[int]** | Heart rate plot range array, e.g. [25, 150] | [optional] 
**heart_rate_hourly_burden** | **object** | Hourly heart rate by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {CountOfRRIntervals, SumOfRRIntervals, MinHR, AverageHR, MaxHR}} | [optional] 
**af_hourly_burden** | **object** | Hourly AF burden by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {CountOfEpisodes, HourlyBurden, StartTimestamp, StopTimestamp, TotalAnalysisDurationOfThisHour, TotalDuration}} | [optional] 
**sve_hourly_burden** | **object** | Hourly SVE burden by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {EctopicBeats, HourlyBurden, StartTimestamp, StopTimestamp, TotalBeats}} | [optional] 
**ve_hourly_burden** | **object** | Hourly VE burden by hour start timestamp: {\&quot;&lt;timestamp&gt;\&quot;: {EctopicBeats, HourlyBurden, StartTimestamp, StopTimestamp, TotalBeats}} | [optional] 
**total_beats** | **int** | Total beats in the recording | [optional] 
**tachy_beats** | **int** | Number of tachycardic beats | [optional] 
**brady_beats** | **int** | Number of bradycardic beats | [optional] 
**hr_density_plot** | **object** | Heart rate density plot: [[timestamp, heartRate], ...] or the compact int32-delta-bpm-v1 encoded object | [optional] 
**ecg_strips** | [**List[EcgStrip]**](EcgStrip.md) | ECG strips for the report | [optional] 
**summary_ecg_strips** | [**List[SummaryEcgStrip]**](SummaryEcgStrip.md) | Summary ECG strips for report summary | [optional] 
**summary_image_list** | [**List[SummaryImage]**](SummaryImage.md) | Summary images associated with the report | [optional] 
**patient_age** | **int** | Patient age calculated from birth date and record start time | [optional] 

## Example

```python
from your_api_client.models.report_objects_response import ReportObjectsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ReportObjectsResponse from a JSON string
report_objects_response_instance = ReportObjectsResponse.from_json(json)
# print the JSON string representation of the object
print(ReportObjectsResponse.to_json())

# convert the object into a dict
report_objects_response_dict = report_objects_response_instance.to_dict()
# create an instance of ReportObjectsResponse from a dict
report_objects_response_from_dict = ReportObjectsResponse.from_dict(report_objects_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


