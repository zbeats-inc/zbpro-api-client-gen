# your_api_client.HealthCheckResourceApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**health_check**](HealthCheckResourceApi.md#health_check) | **GET** / | 


# **health_check**
> str health_check()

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
    api_instance = your_api_client.HealthCheckResourceApi(api_client)

    try:
        api_response = api_instance.health_check()
        print("The response of HealthCheckResourceApi->health_check:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HealthCheckResourceApi->health_check: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

**str**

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

