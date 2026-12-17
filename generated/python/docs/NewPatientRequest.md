# NewPatientRequest

Patient information

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mrn** | **str** | Medical Record Number (MRN) | 
**first_name** | **str** | First Name of the patient | [optional] 
**middle_name** | **str** | Middle Name of the patient | [optional] 
**last_name** | **str** | Last Name of the patient | [optional] 
**birth_date** | **str** | Birth Date in the format of yyyy-MM-dd | [optional] 
**gender** | **str** | Gender | [optional] 

## Example

```python
from your_api_client.models.new_patient_request import NewPatientRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NewPatientRequest from a JSON string
new_patient_request_instance = NewPatientRequest.from_json(json)
# print the JSON string representation of the object
print(NewPatientRequest.to_json())

# convert the object into a dict
new_patient_request_dict = new_patient_request_instance.to_dict()
# create an instance of NewPatientRequest from a dict
new_patient_request_from_dict = NewPatientRequest.from_dict(new_patient_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


