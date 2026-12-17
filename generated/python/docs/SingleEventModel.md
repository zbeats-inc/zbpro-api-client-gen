# SingleEventModel

Single ECG event with annotation and derived values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **int** |  | [optional] 
**event_name** | **str** |  | [optional] 
**trigger_method** | **str** | How the event was triggered. | [optional] 
**start_timestamp** | **int** |  | [optional] 
**duration** | **int** |  | [optional] 
**annotation** | **str** | User annotation for the event. | [optional] 
**print_flag** | **bool** | Whether the event should be printed. | [optional] 
**hr** | **object** | Derived heart-rate statistics for the event. | [optional] 
**patient_events** | [**List[SingleEventModel]**](SingleEventModel.md) |  | [optional] 
**beats** | **Dict[str, str]** |  | [optional] 
**symptoms** | **str** | Symptoms associated with the event. | [optional] 
**activities** | **str** | Activities associated with the event. | [optional] 
**status** | **str** | Current event status. | [optional] 
**color** | **str** | Event display color. | [optional] 
**heart_rate** | **int** | Heart rate value for the event. | [optional] 
**is_sinus** | **int** | Whether the event is sinus. | [optional] 
**stop_timestamp** | **int** |  | [optional] 

## Example

```python
from your_api_client.models.single_event_model import SingleEventModel

# TODO update the JSON string below
json = "{}"
# create an instance of SingleEventModel from a JSON string
single_event_model_instance = SingleEventModel.from_json(json)
# print the JSON string representation of the object
print(SingleEventModel.to_json())

# convert the object into a dict
single_event_model_dict = single_event_model_instance.to_dict()
# create an instance of SingleEventModel from a dict
single_event_model_from_dict = SingleEventModel.from_dict(single_event_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


