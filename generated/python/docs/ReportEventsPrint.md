# ReportEventsPrint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**af** | [**List[RecordHasEvents]**](RecordHasEvents.md) |  | [optional] 
**vt** | [**List[RecordHasEvents]**](RecordHasEvents.md) |  | [optional] 
**av_block** | [**List[RecordHasEvents]**](RecordHasEvents.md) |  | [optional] 
**pause** | [**List[RecordHasEvents]**](RecordHasEvents.md) |  | [optional] 
**svt** | [**List[RecordHasEvents]**](RecordHasEvents.md) |  | [optional] 
**patient_triggered_event** | [**List[RecordHasEvents]**](RecordHasEvents.md) |  | [optional] 

## Example

```python
from your_api_client.models.report_events_print import ReportEventsPrint

# TODO update the JSON string below
json = "{}"
# create an instance of ReportEventsPrint from a JSON string
report_events_print_instance = ReportEventsPrint.from_json(json)
# print the JSON string representation of the object
print(ReportEventsPrint.to_json())

# convert the object into a dict
report_events_print_dict = report_events_print_instance.to_dict()
# create an instance of ReportEventsPrint from a dict
report_events_print_from_dict = ReportEventsPrint.from_dict(report_events_print_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


