# NewRecordRequest

New record information

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patient_id** | **int** | The patient ID. The record will be created under this patient. Patient information must be created in the system before creating record since we need to link the record to an existing patient.  | 
**external_study_id** | **str** | The external study ID. This is an optional field for the record.  | [optional] 
**device_serial_number** | **str** | The device serial number (Alias DeviceSN) for the record. This is an optional field for the record. | [optional] 
**indications** | **str** | The record indications. | [optional] 
**ordering_physician** | **str** | The ordering physician. | [optional] 
**record_start_time** | **datetime** | (Alias StudyStartTime) The record start time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone. If the ECG data file contains the start time information, this field will be override by the start time in the ECG data file. Otherwise this field will be used as the record start time and should be provided. | [optional] 
**study_end_time** | **datetime** | (Alias StudyEndTime) The record end time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone.When both RecordStartTime and RecordEndTime are provided, RecordDuration is calculated from them. | [optional] 
**study_duration** | **int** | Record duration in milliseconds | [optional] 
**medication** | **str** | Medication | [optional] 
**recording_time_zone** | **str** | The recording time zone (Alias TimeZone), e.g. &#39;UTC&#39;. | [optional] 
**device_manufacturer** | **str** | The device manufacturer/model selected for the record. | [optional] 
**lead_configuration** | **str** | (Alias Leads) String enumeration: 1L/1C, 3L/1C, 3L/3C, or 5L/2C. The uploaded source must independently match the qualified configuration. | [optional] 
**study_note** | **str** | Free-text study note, stored as is. Populate StudyNote with the literal value &#39;Daily&#39; for a Daily study. ZBPro otherwise processes the submission as an ordinary Study. | [optional] 

## Example

```python
from your_api_client.models.new_record_request import NewRecordRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NewRecordRequest from a JSON string
new_record_request_instance = NewRecordRequest.from_json(json)
# print the JSON string representation of the object
print(NewRecordRequest.to_json())

# convert the object into a dict
new_record_request_dict = new_record_request_instance.to_dict()
# create an instance of NewRecordRequest from a dict
new_record_request_from_dict = NewRecordRequest.from_dict(new_record_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


