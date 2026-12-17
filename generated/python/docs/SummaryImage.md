# SummaryImage

Summary image metadata used in report generation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Unique identifier for the summary image | [optional] 
**record_id** | **int** | Associated record identifier | [optional] 
**category** | **str** | Category of the summary image | [optional] 
**summary_type** | **str** | Type of summary (e.g., Fastest, Longest) | [optional] 
**image_data** | **str** | Base64-encoded image data | [optional] 
**start_timestamp** | **int** | Start timestamp for the image (epoch millis) | [optional] 
**duration** | **int** | Duration of the image clip in milliseconds | [optional] 
**amplitude_gain** | **int** | Amplitude gain used when capturing the image | [optional] 
**channel** | **str** | ECG channel used for the image | [optional] 
**create_date** | **int** | Creation timestamp (epoch millis) | [optional] 
**last_update** | **int** | Last update timestamp (epoch millis) | [optional] 

## Example

```python
from your_api_client.models.summary_image import SummaryImage

# TODO update the JSON string below
json = "{}"
# create an instance of SummaryImage from a JSON string
summary_image_instance = SummaryImage.from_json(json)
# print the JSON string representation of the object
print(SummaryImage.to_json())

# convert the object into a dict
summary_image_dict = summary_image_instance.to_dict()
# create an instance of SummaryImage from a dict
summary_image_from_dict = SummaryImage.from_dict(summary_image_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


