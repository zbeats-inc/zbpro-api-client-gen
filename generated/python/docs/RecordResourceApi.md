# your_api_client.RecordResourceApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_new_record**](RecordResourceApi.md#add_new_record) | **POST** /api/record | Create record
[**create_study**](RecordResourceApi.md#create_study) | **POST** /api/study/create | Create study record (alias)
[**study_status**](RecordResourceApi.md#study_status) | **GET** /api/study/status | Get study status


# **add_new_record**
> Record add_new_record(idempotency_key, new_record_request)

Create record

Create a new study record for the authenticated user.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.new_record_request import NewRecordRequest
from your_api_client.models.record import Record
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
    api_instance = your_api_client.RecordResourceApi(api_client)
    idempotency_key = 'idempotency_key_example' # str | 
    new_record_request = your_api_client.NewRecordRequest() # NewRecordRequest | 

    try:
        # Create record
        api_response = api_instance.add_new_record(idempotency_key, new_record_request)
        print("The response of RecordResourceApi->add_new_record:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RecordResourceApi->add_new_record: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**|  | 
 **new_record_request** | [**NewRecordRequest**](NewRecordRequest.md)|  | 

### Return type

[**Record**](Record.md)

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

# **create_study**
> Record create_study(idempotency_key, new_record_request)

Create study record (alias)

Creates a study record — identical to POST /record.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.new_record_request import NewRecordRequest
from your_api_client.models.record import Record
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
    api_instance = your_api_client.RecordResourceApi(api_client)
    idempotency_key = 'idempotency_key_example' # str | 
    new_record_request = your_api_client.NewRecordRequest() # NewRecordRequest | 

    try:
        # Create study record (alias)
        api_response = api_instance.create_study(idempotency_key, new_record_request)
        print("The response of RecordResourceApi->create_study:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RecordResourceApi->create_study: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**|  | 
 **new_record_request** | [**NewRecordRequest**](NewRecordRequest.md)|  | 

### Return type

[**Record**](Record.md)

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

# **study_status**
> RecordStatusResponse study_status(record)

Get study status

Check and return the study record status for the supplied record token.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.record_status_response import RecordStatusResponse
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
    api_instance = your_api_client.RecordResourceApi(api_client)
    record = 'record_example' # str | Record token (query parameter 'record')

    try:
        # Get study status
        api_response = api_instance.study_status(record)
        print("The response of RecordResourceApi->study_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RecordResourceApi->study_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **record** | **str**| Record token (query parameter &#39;record&#39;) | 

### Return type

[**RecordStatusResponse**](RecordStatusResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

