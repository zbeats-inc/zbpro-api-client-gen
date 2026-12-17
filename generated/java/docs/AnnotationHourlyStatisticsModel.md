

# AnnotationHourlyStatisticsModel

Hourly statistics model for ECG analysis.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | **String** |  |  [optional] |
|**id** | **Long** | Annotation hourly statistics ID |  [optional] |
|**recordId** | **Long** | Record ID |  [optional] |
|**annotationType** | **String** | Annotation type |  [optional] |
|**annotationName** | **String** | Annotation name |  [optional] |
|**startTimestamp** | **Long** | Start timestamp in milliseconds |  [optional] |
|**startTimestampString** | **String** | Start timestamp as string |  [optional] |
|**stopTimestamp** | **Long** | Stop timestamp in milliseconds |  [optional] |
|**testDuration** | **Integer** | Test duration in seconds |  [optional] |
|**testDurationString** | **String** | Test duration as string |  [optional] |
|**artifactDuration** | **Integer** | Artifact duration in seconds |  [optional] |
|**analysisDuration** | **Integer** | Analysis duration in seconds |  [optional] |
|**analysisDurationString** | **String** | Analysis duration as string |  [optional] |
|**totalBeats** | **Integer** | Total beats count |  [optional] |
|**nBeatsCount** | **Integer** | Normal beats count |  [optional] |
|**averageHR** | **Integer** | Average heart rate |  [optional] |
|**minuteMaxHR** | **Integer** | Maximum heart rate per minute |  [optional] |
|**minuteMinHR** | **Integer** | Minimum heart rate per minute |  [optional] |
|**minuteMaxHRTimestamp** | **Long** | Timestamp of maximum heart rate |  [optional] |
|**minuteMinHRTimestamp** | **Long** | Timestamp of minimum heart rate |  [optional] |
|**minuteAverageHR** | **Integer** | Average heart rate per minute |  [optional] |
|**veBBeatsCount** | **Integer** | Ventricular ectopic beats count |  [optional] |
|**veBBurden** | **Float** | Ventricular ectopic beats burden percentage |  [optional] |
|**veBBurdenString** | **String** | Ventricular ectopic beats burden as string |  [optional] |
|**veBIsolatedBeatsCount** | **Integer** | Isolated ventricular ectopic beats count |  [optional] |
|**veBCoupletEpisodes** | **Integer** | Ventricular couplet episodes count |  [optional] |
|**veBCoupletBeatsCount** | **Integer** | Ventricular couplet beats count |  [optional] |
|**veBBigeminyEpisodes** | **Integer** | Ventricular bigeminy episodes count |  [optional] |
|**veBBigeminyBeatsCount** | **Integer** | Ventricular bigeminy beats count |  [optional] |
|**veBTrigeminyEpisodes** | **Integer** | Ventricular trigeminy episodes count |  [optional] |
|**veBTrigeminyBeatsCount** | **Integer** | Ventricular trigeminy beats count |  [optional] |
|**vtEpisodes** | **Integer** | Ventricular tachycardia episodes count |  [optional] |
|**vtBeatsCount** | **Integer** | Ventricular tachycardia beats count |  [optional] |
|**svEBBeatsCount** | **Integer** | Supraventricular ectopic beats count |  [optional] |
|**svEBBurden** | **Float** | Supraventricular ectopic beats burden percentage |  [optional] |
|**svEBBurdenString** | **String** | Supraventricular ectopic beats burden as string |  [optional] |
|**svEBIsolatedBeatsCount** | **Integer** | Isolated supraventricular ectopic beats count |  [optional] |
|**svEBCoupletEpisodes** | **Integer** | Supraventricular couplet episodes count |  [optional] |
|**svEBCoupletBeatsCount** | **Integer** | Supraventricular couplet beats count |  [optional] |
|**svEBBigeminyEpisodes** | **Integer** | Supraventricular bigeminy episodes count |  [optional] |
|**svEBBigeminyBeatsCount** | **Integer** | Supraventricular bigeminy beats count |  [optional] |
|**svEBTrigeminyEpisodes** | **Integer** | Supraventricular trigeminy episodes count |  [optional] |
|**svEBTrigeminyBeatsCount** | **Integer** | Supraventricular trigeminy beats count |  [optional] |
|**svTEpisodes** | **Integer** | Supraventricular tachycardia episodes count |  [optional] |
|**svTBeatsCount** | **Integer** | Supraventricular tachycardia beats count |  [optional] |
|**SDNN** | **Float** | SDNN - Standard Deviation of NN intervals in milliseconds |  [optional] |
|**pauseEpisodes** | **Integer** | Pause episodes count |  [optional] |
|**pauseBeatsCount** | **Integer** | Pause beats count |  [optional] |
|**longestRRDuration** | **Integer** | Longest RR interval duration in milliseconds |  [optional] |
|**longestRRTimestamp** | **Long** | Timestamp of longest RR interval |  [optional] |
|**afibEpisodes** | **Integer** | Atrial fibrillation episodes count |  [optional] |
|**afibDuration** | **Integer** | Atrial fibrillation duration in seconds |  [optional] |
|**afibBurden** | **Float** | Atrial fibrillation burden percentage |  [optional] |
|**afibBurdenString** | **String** | Atrial fibrillation burden as string |  [optional] |
|**totalRRIntervals** | **Integer** | Total RR intervals count |  [optional] |
|**sumRRIntervals** | **Integer** | Sum of all RR intervals in milliseconds |  [optional] |
|**averageRRInterval** | **Integer** | Average RR interval in milliseconds |  [optional] |
|**maxRRInterval** | **Integer** | Maximum RR interval in milliseconds |  [optional] |
|**maxRRTimestamp** | **Long** | Timestamp of maximum RR interval |  [optional] |
|**minRRInterval** | **Integer** | Minimum RR interval in milliseconds |  [optional] |
|**minRRTimestamp** | **Long** | Timestamp of minimum RR interval |  [optional] |
|**totalNNIntervals** | **Integer** | Total NN intervals count (normal-to-normal) |  [optional] |
|**sumNNIntervals** | **Integer** | Sum of all NN intervals in milliseconds |  [optional] |
|**averageNNInterval** | **Integer** | Average NN interval in milliseconds |  [optional] |
|**maxNNInterval** | **Integer** | Maximum NN interval in milliseconds |  [optional] |
|**maxNNTimestamp** | **Long** | Timestamp of maximum NN interval |  [optional] |
|**minNNInterval** | **Integer** | Minimum NN interval in milliseconds |  [optional] |
|**minNNTimestamp** | **Long** | Timestamp of minimum NN interval |  [optional] |
|**note** | **String** | Additional notes |  [optional] |
|**createDate** | **OffsetDateTime** | Creation date |  [optional] |
|**lastUpdate** | **OffsetDateTime** | Last update date |  [optional] |
|**status** | **String** | Status |  [optional] |



