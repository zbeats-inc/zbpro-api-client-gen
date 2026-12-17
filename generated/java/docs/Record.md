

# Record

Record contains a study metadata and patient information

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | **String** |  |  [optional] |
|**createDate** | **OffsetDateTime** |  |  [optional] |
|**patientID** | **Long** | Patient ID |  [optional] |
|**patient** | [**Patient**](Patient.md) | Patient information |  [optional] |
|**recordToken** | **String** | Record Token |  [optional] |
|**orderingPhysician** | **String** | Ordering physician name |  [optional] |
|**recordStatus** | **String** | Record status: Created, Receiving_Data, Data_Receiving_Failed, Data_Received, Converting_Data, Data_Conversion_Failed, In_Analysis, Analysis_Success, Analysis_Failed, No_Auto_Analysis, Tech_Started, Report_Created, Report_Confirmed, Tech_Restarted, Report_Signed, Report_Received, Archived |  [optional] |
|**recordStartTime** | **OffsetDateTime** | (Alias StudyStartTime) The record start time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone. If the ECG data file contains the start time information, this field will be override by the start time in the ECG data file. Otherwise this field will be used as the record start time and should be provided. |  [optional] |
|**studyEndTime** | **OffsetDateTime** | (Alias StudyEndTime) The record end time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone.When both RecordStartTime and RecordEndTime are provided, RecordDuration is calculated from them. |  [optional] |
|**studyDuration** | **Long** | Record duration in milliseconds |  [optional] |
|**deviceSerialNumber** | **String** | The device serial number (Alias DeviceSN) for the record. This is an optional field for the record. |  [optional] |
|**deviceManufacturer** | **String** | Device manufacturer/model selected for the record |  [optional] |
|**leadConfiguration** | **String** | (Alias Leads) String enumeration: 1L/1C, 3L/1C, 3L/3C, or 5L/2C. The uploaded source must independently match the qualified configuration. |  [optional] |
|**indications** | **String** | The record indications. |  [optional] |
|**studyNote** | **String** | A note for the technician reviewing the record. |  [optional] |
|**medication** | **String** | Medication |  [optional] |
|**recordingTimeZone** | **String** | The recording time zone (Alias TimeZone), e.g. &#39;UTC&#39;. |  [optional] |



