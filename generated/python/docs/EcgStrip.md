# EcgStrip


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**category** | **str** |  | [optional] 
**event_start_time_stamp** | **int** |  | [optional] 
**event_duration** | **int** |  | [optional] 
**plot_start_timestamp** | **int** |  | [optional] 
**plot_duration** | **int** |  | [optional] 
**hr** | **int** |  | [optional] 
**comments** | **str** |  | [optional] 
**left_annotation** | **List[str]** |  | [optional] 
**right_annotation** | **List[str]** |  | [optional] 
**patient_triggered_events** | [**List[SingleEventModel]**](SingleEventModel.md) |  | [optional] 
**report_has_events** | [**ReportHasEvents**](ReportHasEvents.md) |  | [optional] 
**original_event_data** | [**SingleEventModel**](SingleEventModel.md) |  | [optional] 
**record_has_events** | [**RecordHasEvents**](RecordHasEvents.md) |  | [optional] 

## Example

```python
from your_api_client.models.ecg_strip import EcgStrip

# TODO update the JSON string below
json = "{}"
# create an instance of EcgStrip from a JSON string
ecg_strip_instance = EcgStrip.from_json(json)
# print the JSON string representation of the object
print(EcgStrip.to_json())

# convert the object into a dict
ecg_strip_dict = ecg_strip_instance.to_dict()
# create an instance of EcgStrip from a dict
ecg_strip_from_dict = EcgStrip.from_dict(ecg_strip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


