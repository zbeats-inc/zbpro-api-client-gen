# RecordHasEvents


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**create_date** | **datetime** |  | [optional] 
**id** | **int** |  | [optional] 
**event_type_id** | **int** |  | [optional] 
**record_id** | **int** |  | [optional] 
**start_timestamp** | **datetime** |  | [optional] 
**duration** | **int** |  | [optional] 
**beat2_beat_duration** | **int** |  | [optional] 
**trigger_by_user_id** | **int** |  | [optional] 
**trigger_by_patient_id** | **int** |  | [optional] 
**heart_rate** | **int** |  | [optional] 
**reviewed_by** | **int** |  | [optional] 
**is_sinus** | **int** |  | [optional] 
**beat_count** | **int** |  | [optional] 
**symptoms** | **str** |  | [optional] 
**event_name** | **str** |  | [optional] 
**activities** | **str** |  | [optional] 
**channel** | **str** |  | [optional] 
**st_magnitude** | **float** |  | [optional] 
**color** | **str** |  | [optional] 
**has_report** | **bool** |  | [optional] 
**associated_with_record_has_events_id** | **int** |  | [optional] 
**need_to_review** | **bool** |  | [optional] 
**is_updating** | **int** |  | [optional] 
**need_human_review** | **int** |  | [optional] 
**onset_strip_start_timestamp** | **datetime** |  | [optional] 
**onset_strip_hr** | **int** |  | [optional] 
**fastest_strip_start_timestamp** | **datetime** |  | [optional] 
**fastest_strip_hr** | **int** |  | [optional] 
**offset_strip_start_timestamp** | **datetime** |  | [optional] 
**offset_strip_hr** | **int** |  | [optional] 

## Example

```python
from your_api_client.models.record_has_events import RecordHasEvents

# TODO update the JSON string below
json = "{}"
# create an instance of RecordHasEvents from a JSON string
record_has_events_instance = RecordHasEvents.from_json(json)
# print the JSON string representation of the object
print(RecordHasEvents.to_json())

# convert the object into a dict
record_has_events_dict = record_has_events_instance.to_dict()
# create an instance of RecordHasEvents from a dict
record_has_events_from_dict = RecordHasEvents.from_dict(record_has_events_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


