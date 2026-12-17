

# RecordStatusResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**code** | **Integer** | Response code |  [optional] |
|**body** | **String** | Integration-status alias of the study record |  [optional] |
|**patientID** | **String** | Patient ID associated with the study record |  [optional] |
|**recordToken** | **String** | Record token used to identify the study record |  [optional] |
|**recordStatus** | [**RecordStatusEnum**](#RecordStatusEnum) | Current record workflow status |  [optional] |
|**reasonCode** | **String** | Reason code for the current record status; SNR_AT_OR_BELOW_THRESHOLD or null |  [optional] |
|**study** | [**Record**](Record.md) | Study record details |  [optional] |



## Enum: RecordStatusEnum

| Name | Value |
|---- | -----|
| CREATED | &quot;Created&quot; |
| RECEIVING_DATA | &quot;Receiving_Data&quot; |
| DATA_RECEIVED | &quot;Data_Received&quot; |
| DATA_RECEIVING_FAILED | &quot;Data_Receiving_Failed&quot; |
| CONVERTING_DATA | &quot;Converting_Data&quot; |
| DATA_CONVERSION_FAILED | &quot;Data_Conversion_Failed&quot; |
| IN_ANALYSIS | &quot;In_Analysis&quot; |
| ANALYSIS_SUCCESS | &quot;Analysis_Success&quot; |
| ANALYSIS_FAILED | &quot;Analysis_Failed&quot; |
| NO_AUTO_ANALYSIS | &quot;No_Auto_Analysis&quot; |
| TECH_STARTED | &quot;Tech_Started&quot; |
| REPORT_CREATED | &quot;Report_Created&quot; |
| REPORT_CONFIRMED | &quot;Report_Confirmed&quot; |
| TECH_RESTARTED | &quot;Tech_Restarted&quot; |
| REPORT_SIGNED | &quot;Report_Signed&quot; |
| REPORT_RECEIVED | &quot;Report_Received&quot; |
| ARCHIVED | &quot;Archived&quot; |



