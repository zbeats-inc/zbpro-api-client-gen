

# SingleEventModel

Single ECG event with annotation and derived values.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**eventId** | **Long** |  |  [optional] |
|**eventName** | [**EventNameEnum**](#EventNameEnum) |  |  [optional] |
|**triggerMethod** | [**TriggerMethodEnum**](#TriggerMethodEnum) | How the event was triggered. |  [optional] |
|**startTimestamp** | **Long** |  |  [optional] |
|**duration** | **Integer** |  |  [optional] |
|**annotation** | **String** | User annotation for the event. |  [optional] |
|**printFlag** | **Boolean** | Whether the event should be printed. |  [optional] |
|**HR** | **Object** | Derived heart-rate statistics for the event. |  [optional] |
|**patientEvents** | [**Set&lt;SingleEventModel&gt;**](SingleEventModel.md) |  |  [optional] |
|**beats** | **Map&lt;String, String&gt;** |  |  [optional] |
|**symptoms** | **String** | Symptoms associated with the event. |  [optional] |
|**activities** | **String** | Activities associated with the event. |  [optional] |
|**status** | **String** | Current event status. |  [optional] |
|**color** | **String** | Event display color. |  [optional] |
|**heartRate** | **Integer** | Heart rate value for the event. |  [optional] |
|**isSinus** | **Integer** | Whether the event is sinus. |  [optional] |
|**stopTimestamp** | **Long** |  |  [optional] |



## Enum: EventNameEnum

| Name | Value |
|---- | -----|
| NSR | &quot;NSR&quot; |
| TACHY | &quot;Tachy&quot; |
| BRADY | &quot;Brady&quot; |
| PAUSE | &quot;Pause&quot; |
| SVT | &quot;SVT&quot; |
| A_FIB | &quot;AFib&quot; |
| AFL | &quot;AFL&quot; |
| SVBI | &quot;SVBi&quot; |
| SV_TRI | &quot;SVTri&quot; |
| SVC | &quot;SVc&quot; |
| SVE_RUN | &quot;SVERun&quot; |
| AVJ | &quot;AVJ&quot; |
| AVB2_M1 | &quot;AVB2M1&quot; |
| AVB2_M2 | &quot;AVB2M2&quot; |
| AVB3 | &quot;AVB3&quot; |
| VT | &quot;VT&quot; |
| V_FIB | &quot;VFib&quot; |
| VBI | &quot;VBi&quot; |
| V_TRI | &quot;VTri&quot; |
| VC | &quot;Vc&quot; |
| IVR | &quot;IVR&quot; |
| PATIENT_TRIGGERED_EVENT | &quot;PatientTriggeredEvent&quot; |
| ARTIFACT | &quot;Artifact&quot; |
| UNCLASSIFIED | &quot;Unclassified&quot; |
| LONG_RR | &quot;LongRR&quot; |
| V | &quot;V&quot; |
| S | &quot;S&quot; |
| N | &quot;N&quot; |
| Q | &quot;Q&quot; |
| MAX_HR | &quot;MaxHR&quot; |
| MIN_HR | &quot;MinHR&quot; |
| LONGEST_RR | &quot;LongestRR&quot; |
| NOISE | &quot;Noise&quot; |
| PACED | &quot;Paced&quot; |
| SA | &quot;SA&quot; |
| CUSTOM | &quot;Custom&quot; |
| AVB2 | &quot;AVB2&quot; |
| AVB1 | &quot;AVB1&quot; |
| PE | &quot;PE&quot; |
| VFL | &quot;VFL&quot; |
| VER | &quot;VER&quot; |
| AF | &quot;AF&quot; |
| MANUAL_STRIPS | &quot;ManualStrips&quot; |
| MINUTE_STRIPS | &quot;MinuteStrips&quot; |
| ST_ELEVATION | &quot;STElevation&quot; |
| ST_DEPRESSION | &quot;STDepression&quot; |
| ST_CHANGE | &quot;STChange&quot; |
| B | &quot;B&quot; |
| R | &quot;R&quot; |
| K | &quot;K&quot; |
| O | &quot;O&quot; |
| L | &quot;L&quot; |
| J | &quot;J&quot; |
| G | &quot;G&quot; |
| E | &quot;E&quot; |
| F | &quot;F&quot; |
| W | &quot;W&quot; |
| H | &quot;H&quot; |
| AER | &quot;AER&quot; |
| JBI | &quot;JBi&quot; |
| J_TRI | &quot;JTri&quot; |
| JT | &quot;JT&quot; |
| JER | &quot;JER&quot; |
| A | &quot;A&quot; |



## Enum: TriggerMethodEnum

| Name | Value |
|---- | -----|
| ALGORITHM | &quot;Algorithm&quot; |
| PATIENT | &quot;Patient&quot; |
| TECHNICIAN | &quot;Technician&quot; |



