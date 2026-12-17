# ReportHasEvents

ECG event information included in a report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Report event ID | [optional] 
**record_id** | **int** | Record ID | [optional] 
**start_timestamp** | **datetime** | Start timestamp of the event | [optional] 
**beat_timestamp** | **int** | Exact timestamp of the reported beat | [optional] 
**event_start_time_stamp** | **datetime** | Event start timestamp | [optional] 
**plot_start_timestamp** | **datetime** | Plot start timestamp | [optional] 
**duration** | **int** | Duration of this ReportHasEvents in milliseconds. Default: 10,000ms. | [optional] 
**highlight_start_timestamp** | **datetime** | Highlighted segment start timestamp | [optional] 
**highlight_duration** | **int** | Highlighted segment duration in milliseconds | [optional] 
**event_type_id** | **int** | Event type ID | [optional] 
**event_name** | **str** | Event name | [optional] 
**morphology_image_content** | **str** | Morphology image content | [optional] 
**image** | **str** | Image data | [optional] 
**summary_image** | **str** | Summary image data | [optional] 
**activities** | **str** | Activities during the event | [optional] 
**symptoms** | **str** | Symptoms during the event | [optional] 
**strip_title** | **str** | Strip title | [optional] 
**comments** | **str** | Comments about the event | [optional] 
**major_channel** | **str** | Major channel for ECG display | [optional] 
**ref_channel** | **str** | Reference channel for ECG display | [optional] 
**cluster_count** | **int** | Cluster count | [optional] 
**amplitude_gain** | **float** | Amplitude gain setting | [optional] 
**paper_speed** | **float** | Paper speed in mm/s | [optional] 
**notes** | **str** | Additional notes | [optional] 
**hr** | **int** | Heart rate during the event | [optional] 
**strip_type** | **int** | Strip type | [optional] 
**display_event_type_ids** | **str** | Display event type IDs | [optional] 
**label** | **str** | Event label | [optional] 
**display_event_type_names** | **List[str]** | Display event type names | [optional] 
**record_has_events_id** | **int** | Record has events ID | [optional] 
**morphology_id** | **int** | Morphology ID | [optional] 
**is_show_summary** | **bool** | Show summary flag | [optional] 
**is_show_lorenz_plot** | **bool** | Show Lorenz plot flag | [optional] 
**is_show_density_plot** | **bool** | Show density plot flag | [optional] 
**image_create_date** | **datetime** | Image creation date | [optional] 
**sort** | **int** | Sort order | [optional] 
**color** | **str** | Color for display | [optional] 
**strip_image_base64** | **str** | Strip image in Base64 encoding | [optional] 
**strip_image_mime_type** | **str** | Strip image MIME type | [optional] 
**strip_image_size** | **int** | Strip image size in bytes | [optional] 

## Example

```python
from your_api_client.models.report_has_events import ReportHasEvents

# TODO update the JSON string below
json = "{}"
# create an instance of ReportHasEvents from a JSON string
report_has_events_instance = ReportHasEvents.from_json(json)
# print the JSON string representation of the object
print(ReportHasEvents.to_json())

# convert the object into a dict
report_has_events_dict = report_has_events_instance.to_dict()
# create an instance of ReportHasEvents from a dict
report_has_events_from_dict = ReportHasEvents.from_dict(report_has_events_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


