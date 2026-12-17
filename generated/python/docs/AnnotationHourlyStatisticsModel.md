# AnnotationHourlyStatisticsModel

Hourly statistics model for ECG analysis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**id** | **int** | Annotation hourly statistics ID | [optional] 
**record_id** | **int** | Record ID | [optional] 
**annotation_type** | **str** | Annotation type | [optional] 
**annotation_name** | **str** | Annotation name | [optional] 
**start_timestamp** | **int** | Start timestamp in milliseconds | [optional] 
**start_timestamp_string** | **str** | Start timestamp as string | [optional] 
**stop_timestamp** | **int** | Stop timestamp in milliseconds | [optional] 
**test_duration** | **int** | Test duration in seconds | [optional] 
**test_duration_string** | **str** | Test duration as string | [optional] 
**artifact_duration** | **int** | Artifact duration in seconds | [optional] 
**analysis_duration** | **int** | Analysis duration in seconds | [optional] 
**analysis_duration_string** | **str** | Analysis duration as string | [optional] 
**total_beats** | **int** | Total beats count | [optional] 
**n_beats_count** | **int** | Normal beats count | [optional] 
**average_hr** | **int** | Average heart rate | [optional] 
**minute_max_hr** | **int** | Maximum heart rate per minute | [optional] 
**minute_min_hr** | **int** | Minimum heart rate per minute | [optional] 
**minute_max_hr_timestamp** | **int** | Timestamp of maximum heart rate | [optional] 
**minute_min_hr_timestamp** | **int** | Timestamp of minimum heart rate | [optional] 
**minute_average_hr** | **int** | Average heart rate per minute | [optional] 
**veb_beats_count** | **int** | Ventricular ectopic beats count | [optional] 
**veb_burden** | **float** | Ventricular ectopic beats burden percentage | [optional] 
**veb_burden_string** | **str** | Ventricular ectopic beats burden as string | [optional] 
**veb_isolated_beats_count** | **int** | Isolated ventricular ectopic beats count | [optional] 
**veb_couplet_episodes** | **int** | Ventricular couplet episodes count | [optional] 
**veb_couplet_beats_count** | **int** | Ventricular couplet beats count | [optional] 
**veb_bigeminy_episodes** | **int** | Ventricular bigeminy episodes count | [optional] 
**veb_bigeminy_beats_count** | **int** | Ventricular bigeminy beats count | [optional] 
**veb_trigeminy_episodes** | **int** | Ventricular trigeminy episodes count | [optional] 
**veb_trigeminy_beats_count** | **int** | Ventricular trigeminy beats count | [optional] 
**vt_episodes** | **int** | Ventricular tachycardia episodes count | [optional] 
**vt_beats_count** | **int** | Ventricular tachycardia beats count | [optional] 
**sveb_beats_count** | **int** | Supraventricular ectopic beats count | [optional] 
**sveb_burden** | **float** | Supraventricular ectopic beats burden percentage | [optional] 
**sveb_burden_string** | **str** | Supraventricular ectopic beats burden as string | [optional] 
**sveb_isolated_beats_count** | **int** | Isolated supraventricular ectopic beats count | [optional] 
**sveb_couplet_episodes** | **int** | Supraventricular couplet episodes count | [optional] 
**sveb_couplet_beats_count** | **int** | Supraventricular couplet beats count | [optional] 
**sveb_bigeminy_episodes** | **int** | Supraventricular bigeminy episodes count | [optional] 
**sveb_bigeminy_beats_count** | **int** | Supraventricular bigeminy beats count | [optional] 
**sveb_trigeminy_episodes** | **int** | Supraventricular trigeminy episodes count | [optional] 
**sveb_trigeminy_beats_count** | **int** | Supraventricular trigeminy beats count | [optional] 
**svt_episodes** | **int** | Supraventricular tachycardia episodes count | [optional] 
**svt_beats_count** | **int** | Supraventricular tachycardia beats count | [optional] 
**sdnn** | **float** | SDNN - Standard Deviation of NN intervals in milliseconds | [optional] 
**pause_episodes** | **int** | Pause episodes count | [optional] 
**pause_beats_count** | **int** | Pause beats count | [optional] 
**longest_rr_duration** | **int** | Longest RR interval duration in milliseconds | [optional] 
**longest_rr_timestamp** | **int** | Timestamp of longest RR interval | [optional] 
**afib_episodes** | **int** | Atrial fibrillation episodes count | [optional] 
**afib_duration** | **int** | Atrial fibrillation duration in seconds | [optional] 
**afib_burden** | **float** | Atrial fibrillation burden percentage | [optional] 
**afib_burden_string** | **str** | Atrial fibrillation burden as string | [optional] 
**total_rr_intervals** | **int** | Total RR intervals count | [optional] 
**sum_rr_intervals** | **int** | Sum of all RR intervals in milliseconds | [optional] 
**average_rr_interval** | **int** | Average RR interval in milliseconds | [optional] 
**max_rr_interval** | **int** | Maximum RR interval in milliseconds | [optional] 
**max_rr_timestamp** | **int** | Timestamp of maximum RR interval | [optional] 
**min_rr_interval** | **int** | Minimum RR interval in milliseconds | [optional] 
**min_rr_timestamp** | **int** | Timestamp of minimum RR interval | [optional] 
**total_nn_intervals** | **int** | Total NN intervals count (normal-to-normal) | [optional] 
**sum_nn_intervals** | **int** | Sum of all NN intervals in milliseconds | [optional] 
**average_nn_interval** | **int** | Average NN interval in milliseconds | [optional] 
**max_nn_interval** | **int** | Maximum NN interval in milliseconds | [optional] 
**max_nn_timestamp** | **int** | Timestamp of maximum NN interval | [optional] 
**min_nn_interval** | **int** | Minimum NN interval in milliseconds | [optional] 
**min_nn_timestamp** | **int** | Timestamp of minimum NN interval | [optional] 
**note** | **str** | Additional notes | [optional] 
**create_date** | **datetime** | Creation date | [optional] 
**last_update** | **datetime** | Last update date | [optional] 
**status** | **str** | Status | [optional] 

## Example

```python
from your_api_client.models.annotation_hourly_statistics_model import AnnotationHourlyStatisticsModel

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationHourlyStatisticsModel from a JSON string
annotation_hourly_statistics_model_instance = AnnotationHourlyStatisticsModel.from_json(json)
# print the JSON string representation of the object
print(AnnotationHourlyStatisticsModel.to_json())

# convert the object into a dict
annotation_hourly_statistics_model_dict = annotation_hourly_statistics_model_instance.to_dict()
# create an instance of AnnotationHourlyStatisticsModel from a dict
annotation_hourly_statistics_model_from_dict = AnnotationHourlyStatisticsModel.from_dict(annotation_hourly_statistics_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


