# SoftwareIdentification


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**udi_di** | **str** | Device Identifier assigned to the product | [optional] 
**udi_pi** | [**UdiPi**](UdiPi.md) |  | [optional] 
**full_udi_string** | **str** | Full UDI: Device Identifier followed by the product version | [optional] 

## Example

```python
from your_api_client.models.software_identification import SoftwareIdentification

# TODO update the JSON string below
json = "{}"
# create an instance of SoftwareIdentification from a JSON string
software_identification_instance = SoftwareIdentification.from_json(json)
# print the JSON string representation of the object
print(SoftwareIdentification.to_json())

# convert the object into a dict
software_identification_dict = software_identification_instance.to_dict()
# create an instance of SoftwareIdentification from a dict
software_identification_from_dict = SoftwareIdentification.from_dict(software_identification_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


