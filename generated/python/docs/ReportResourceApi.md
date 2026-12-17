# your_api_client.ReportResourceApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_pdf**](ReportResourceApi.md#get_pdf) | **GET** /api/report/pdf | Get PDF report
[**get_report_objects**](ReportResourceApi.md#get_report_objects) | **GET** /api/report/objects | Get report objects
[**get_report_result**](ReportResourceApi.md#get_report_result) | **GET** /api/report/result | Get report result


# **get_pdf**
> bytes get_pdf(record)

Get PDF report

Get the released PDF report for a record.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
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
    api_instance = your_api_client.ReportResourceApi(api_client)
    record = 'record_example' # str | Record token

    try:
        # Get PDF report
        api_response = api_instance.get_pdf(record)
        print("The response of ReportResourceApi->get_pdf:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReportResourceApi->get_pdf: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **record** | **str**| Record token | 

### Return type

**bytes**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pdf

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_report_objects**
> ReportObjectsResponse get_report_objects(record)

Get report objects

Return approved report-supporting ECG strips, graph datasets, summaries, annotations, and findings when configured.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.report_objects_response import ReportObjectsResponse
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
    api_instance = your_api_client.ReportResourceApi(api_client)
    record = 'record_example' # str | Record token

    try:
        # Get report objects
        api_response = api_instance.get_report_objects(record)
        print("The response of ReportResourceApi->get_report_objects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReportResourceApi->get_report_objects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **record** | **str**| Record token | 

### Return type

[**ReportObjectsResponse**](ReportObjectsResponse.md)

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

# **get_report_result**
> ReportResultResponse get_report_result(record)

Get report result

Return structured automated-analysis results when the applicable processing status permits retrieval.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.report_result_response import ReportResultResponse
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
    api_instance = your_api_client.ReportResourceApi(api_client)
    record = 'record_example' # str | Record token

    try:
        # Get report result
        api_response = api_instance.get_report_result(record)
        print("The response of ReportResourceApi->get_report_result:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReportResourceApi->get_report_result: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **record** | **str**| Record token | 

### Return type

[**ReportResultResponse**](ReportResultResponse.md)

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

