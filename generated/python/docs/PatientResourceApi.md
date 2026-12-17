# your_api_client.PatientResourceApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add**](PatientResourceApi.md#add) | **POST** /api/patient | Create patient
[**create_patient**](PatientResourceApi.md#create_patient) | **POST** /api/patient/create | Create patient (alias)


# **add**
> Patient add(idempotency_key, new_patient_request)

Create patient

Create a new patient

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.new_patient_request import NewPatientRequest
from your_api_client.models.patient import Patient
from your_api_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = your_api_client.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = your_api_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with your_api_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = your_api_client.PatientResourceApi(api_client)
    idempotency_key = 'idempotency_key_example' # str | 
    new_patient_request = your_api_client.NewPatientRequest() # NewPatientRequest | 

    try:
        # Create patient
        api_response = api_instance.add(idempotency_key, new_patient_request)
        print("The response of PatientResourceApi->add:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PatientResourceApi->add: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**|  | 
 **new_patient_request** | [**NewPatientRequest**](NewPatientRequest.md)|  | 

### Return type

[**Patient**](Patient.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_patient**
> Patient create_patient(idempotency_key, new_patient_request)

Create patient (alias)

Creates a patient record — delegates to POST /patient.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.new_patient_request import NewPatientRequest
from your_api_client.models.patient import Patient
from your_api_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = your_api_client.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = your_api_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with your_api_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = your_api_client.PatientResourceApi(api_client)
    idempotency_key = 'idempotency_key_example' # str | 
    new_patient_request = your_api_client.NewPatientRequest() # NewPatientRequest | 

    try:
        # Create patient (alias)
        api_response = api_instance.create_patient(idempotency_key, new_patient_request)
        print("The response of PatientResourceApi->create_patient:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PatientResourceApi->create_patient: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**|  | 
 **new_patient_request** | [**NewPatientRequest**](NewPatientRequest.md)|  | 

### Return type

[**Patient**](Patient.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

