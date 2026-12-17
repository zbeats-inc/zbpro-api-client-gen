# UdiPi


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**software_version** | **str** |  | [optional] 
**build_number** | **str** |  | [optional] 

## Example

```python
from your_api_client.models.udi_pi import UdiPi

# TODO update the JSON string below
json = "{}"
# create an instance of UdiPi from a JSON string
udi_pi_instance = UdiPi.from_json(json)
# print the JSON string representation of the object
print(UdiPi.to_json())

# convert the object into a dict
udi_pi_dict = udi_pi_instance.to_dict()
# create an instance of UdiPi from a dict
udi_pi_from_dict = UdiPi.from_dict(udi_pi_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


