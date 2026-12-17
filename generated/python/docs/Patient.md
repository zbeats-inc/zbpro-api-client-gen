# Patient


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mrn** | **str** | Medical Record Number (MRN) | 
**first_name** | **str** | First Name of the patient | [optional] 
**middle_name** | **str** | Middle Name of the patient | [optional] 
**last_name** | **str** | Last Name of the patient | [optional] 
**birth_date** | **str** | Birth Date in the format of yyyy-MM-dd | [optional] 
**gender** | **str** | Gender | [optional] 
**patient_id** | **int** | Patient ID | [optional] 

## Example

```python
from your_api_client.models.patient import Patient

# TODO update the JSON string below
json = "{}"
# create an instance of Patient from a JSON string
patient_instance = Patient.from_json(json)
# print the JSON string representation of the object
print(Patient.to_json())

# convert the object into a dict
patient_dict = patient_instance.to_dict()
# create an instance of Patient from a dict
patient_from_dict = Patient.from_dict(patient_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


