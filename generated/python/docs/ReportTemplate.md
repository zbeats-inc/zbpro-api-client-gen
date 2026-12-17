# ReportTemplate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**id** | **int** |  | [optional] 
**name** | **str** |  | [optional] 
**content** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**create_date** | **datetime** |  | [optional] 
**last_update** | **datetime** |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from your_api_client.models.report_template import ReportTemplate

# TODO update the JSON string below
json = "{}"
# create an instance of ReportTemplate from a JSON string
report_template_instance = ReportTemplate.from_json(json)
# print the JSON string representation of the object
print(ReportTemplate.to_json())

# convert the object into a dict
report_template_dict = report_template_instance.to_dict()
# create an instance of ReportTemplate from a dict
report_template_from_dict = ReportTemplate.from_dict(report_template_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


