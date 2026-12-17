

# NewRecordRequest

New record information

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**patientID** | **Long** | The patient ID. The record will be created under this patient. Patient information must be created in the system before creating record since we need to link the record to an existing patient.  |  |
|**externalStudyID** | **String** | The external study ID. This is an optional field for the record.  |  [optional] |
|**deviceSerialNumber** | **String** | The device serial number (Alias DeviceSN) for the record. This is an optional field for the record. |  [optional] |
|**indications** | **String** | The record indications. |  [optional] |
|**orderingPhysician** | **String** | The ordering physician. |  [optional] |
|**recordStartTime** | **OffsetDateTime** | (Alias StudyStartTime) The record start time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone. If the ECG data file contains the start time information, this field will be override by the start time in the ECG data file. Otherwise this field will be used as the record start time and should be provided. |  [optional] |
|**studyEndTime** | **OffsetDateTime** | (Alias StudyEndTime) The record end time (optional). Local source-clock string: YYYY-MM-DDTHH:mm:ss with optional fractional seconds and no time-zone offset. Preserve exactly as received; never convert to UTC or another time zone.When both RecordStartTime and RecordEndTime are provided, RecordDuration is calculated from them. |  [optional] |
|**studyDuration** | **Long** | Record duration in milliseconds |  [optional] |
|**medication** | **String** | Medication |  [optional] |
|**recordingTimeZone** | **String** | The recording time zone (Alias TimeZone), e.g. &#39;UTC&#39;. |  [optional] |
|**deviceManufacturer** | **String** | The device manufacturer/model selected for the record. |  [optional] |
|**leadConfiguration** | **String** | (Alias Leads) String enumeration: 1L/1C, 3L/1C, 3L/3C, or 5L/2C. The uploaded source must independently match the qualified configuration. |  [optional] |
|**studyNote** | **String** | Free-text study note, stored as is. Populate StudyNote with the literal value &#39;Daily&#39; for a Daily study. ZBPro otherwise processes the submission as an ordinary Study. |  [optional] |



