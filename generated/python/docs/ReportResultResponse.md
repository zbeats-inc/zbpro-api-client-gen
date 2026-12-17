# ReportResultResponse

Report result in JSON format.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patient_id** | **str** | Patient ID associated with the study record. | [optional] 
**record_token** | **str** | Record token of the study record. | [optional] 
**record_status** | **str** | Current record workflow status. | [optional] 
**study_meta** | [**Record**](Record.md) | Study record information. | [optional] 

## Example

```python
from your_api_client.models.report_result_response import ReportResultResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ReportResultResponse from a JSON string
report_result_response_instance = ReportResultResponse.from_json(json)
# print the JSON string representation of the object
print(ReportResultResponse.to_json())

# convert the object into a dict
report_result_response_dict = report_result_response_instance.to_dict()
# create an instance of ReportResultResponse from a dict
report_result_response_from_dict = ReportResultResponse.from_dict(report_result_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


