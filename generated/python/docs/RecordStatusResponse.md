# RecordStatusResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **int** | Response code | [optional] 
**body** | **str** | Integration-status alias of the study record | [optional] 
**patient_id** | **str** | Patient ID associated with the study record | [optional] 
**record_token** | **str** | Record token used to identify the study record | [optional] 
**record_status** | **str** | Current record workflow status | [optional] 
**reason_code** | **str** | Reason code for the current record status; SNR_AT_OR_BELOW_THRESHOLD or null | [optional] 
**study** | [**Record**](Record.md) | Study record details | [optional] 

## Example

```python
from your_api_client.models.record_status_response import RecordStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RecordStatusResponse from a JSON string
record_status_response_instance = RecordStatusResponse.from_json(json)
# print the JSON string representation of the object
print(RecordStatusResponse.to_json())

# convert the object into a dict
record_status_response_dict = record_status_response_instance.to_dict()
# create an instance of RecordStatusResponse from a dict
record_status_response_from_dict = RecordStatusResponse.from_dict(record_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


