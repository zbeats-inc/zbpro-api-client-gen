# ApiStatusResponse

Identity and customer-facing availability of the deployed API

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **str** |  | [optional] 
**product_version** | **str** | Version of the complete deployed ZBPro product release | [optional] 
**api_version** | **str** | Version of the customer-facing API contract defined by the controlled OpenAPI specification | [optional] 
**build_identifier** | **str** |  | [optional] 
**software_identification** | [**SoftwareIdentification**](SoftwareIdentification.md) | Device identification shown on the Primary Device Label; omitted until a Device Identifier is configured for the release | [optional] 
**environment** | **str** |  | [optional] 

## Example

```python
from your_api_client.models.api_status_response import ApiStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ApiStatusResponse from a JSON string
api_status_response_instance = ApiStatusResponse.from_json(json)
# print the JSON string representation of the object
print(ApiStatusResponse.to_json())

# convert the object into a dict
api_status_response_dict = api_status_response_instance.to_dict()
# create an instance of ApiStatusResponse from a dict
api_status_response_from_dict = ApiStatusResponse.from_dict(api_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


