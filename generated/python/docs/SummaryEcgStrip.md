# SummaryEcgStrip

Summary information for an ECG strip used in reports

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Unique identifier for the ECG strip | [optional] 
**start_timestamp** | **int** | Start timestamp of the strip (epoch millis) | [optional] 
**event_start_time_stamp** | **int** | Event start timestamp (epoch millis) | [optional] 
**plot_start_timestamp** | **int** | Plot start timestamp (epoch millis) | [optional] 
**duration** | **int** | Duration of the event in milliseconds | [optional] 
**event_name** | **str** | Event name/category | [optional] 
**activities** | **str** | Related activities notes | [optional] 
**symptoms** | **str** | Patient reported symptoms | [optional] 
**strip_title** | **str** | Title of the strip shown in reports | [optional] 
**comments** | **str** | Additional comments for the strip | [optional] 
**major_channel** | **str** | Primary ECG channel for the strip | [optional] 
**cluster_count** | **int** | Cluster count associated with this strip | [optional] 
**notes** | **str** | Notes for the strip | [optional] 
**hr** | **int** | Heart rate at the event (bpm) | [optional] 
**label** | **str** | Label for the strip (e.g., onset) | [optional] 
**is_show_summary** | **bool** | Whether to show summary for this strip | [optional] 
**is_show_lorenz_plot** | **bool** | Whether to show Lorenz plot for this strip | [optional] 
**is_show_density_plot** | **bool** | Whether to show density plot for this strip | [optional] 
**sort** | **int** | Sort order of the strip | [optional] 
**strip_duration** | **int** | Duration of the displayed strip segment | [optional] 
**category** | **str** | Category of the strip | [optional] 
**right_annotation** | **List[str]** | Right side annotations for the strip | [optional] 
**left_annotation** | **List[str]** | Left side annotations for the strip | [optional] 

## Example

```python
from your_api_client.models.summary_ecg_strip import SummaryEcgStrip

# TODO update the JSON string below
json = "{}"
# create an instance of SummaryEcgStrip from a JSON string
summary_ecg_strip_instance = SummaryEcgStrip.from_json(json)
# print the JSON string representation of the object
print(SummaryEcgStrip.to_json())

# convert the object into a dict
summary_ecg_strip_dict = summary_ecg_strip_instance.to_dict()
# create an instance of SummaryEcgStrip from a dict
summary_ecg_strip_from_dict = SummaryEcgStrip.from_dict(summary_ecg_strip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


