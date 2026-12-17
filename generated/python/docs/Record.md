# Record

Record contains a study metadata and patient information

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**create_date** | **datetime** |  | [optional] 
**patient_id** | **int** | Patient ID | [optional] 
**patient** | [**Patient**](Patient.md) | Patient information | [optional] 
**record_token** | **str** | Record Token | [optional] 
**ordering_physician** | **str** | Ordering physician name | [optional] 
**record_status** | **str** | Record status: Created, Receiving_Data, Data_Receiving_Failed, Data_Received, Converting_Data, Data_Conversion_Failed, In_Analysis, Analysis_Success, Analysis_Failed, No_Auto_Analysis, Tech_Started, Report_Created, Report_Confirmed, Tech_Restarted, Report_Signed, Report_Received, Archived | [optional] 
**record_start_time** | **datetime** | (Alias StudyStartTime) The record start time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone. If the ECG data file contains the start time information, this field will be override by the start time in the ECG data file. Otherwise this field will be used as the record start time and should be provided. | [optional] 
**study_end_time** | **datetime** | (Alias StudyEndTime) The record end time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone.When both RecordStartTime and RecordEndTime are provided, RecordDuration is calculated from them. | [optional] 
**study_duration** | **int** | Record duration in milliseconds | [optional] 
**device_serial_number** | **str** | The device serial number (Alias DeviceSN) for the record. This is an optional field for the record. | [optional] 
**device_manufacturer** | **str** | Device manufacturer/model selected for the record | [optional] 
**lead_configuration** | **str** | (Alias Leads) String enumeration: 1L/1C, 3L/1C, 3L/3C, or 5L/2C. The uploaded source must independently match the qualified configuration. | [optional] 
**indications** | **str** | The record indications. | [optional] 
**study_note** | **str** | A note for the technician reviewing the record. | [optional] 
**medication** | **str** | Medication | [optional] 
**recording_time_zone** | **str** | The recording time zone (Alias TimeZone), e.g. &#39;UTC&#39;. | [optional] 

## Example

```python
from your_api_client.models.record import Record

# TODO update the JSON string below
json = "{}"
# create an instance of Record from a JSON string
record_instance = Record.from_json(json)
# print the JSON string representation of the object
print(Record.to_json())

# convert the object into a dict
record_dict = record_instance.to_dict()
# create an instance of Record from a dict
record_from_dict = Record.from_dict(record_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


