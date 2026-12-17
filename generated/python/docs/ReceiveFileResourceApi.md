# your_api_client.ReceiveFileResourceApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**receive_file**](ReceiveFileResourceApi.md#receive_file) | **POST** /api/file | ECG File Upload


# **receive_file**
> FileUploadResponse receive_file(record, type, files, name=name)

ECG File Upload

Uploads one or more ECG data files to a record. Supported formats: MIT-BIH (*.hea, *.dat), EDF (*.edf), and ISHNE. The request supports both application/octet-stream and multipart/form-data content types.

### Example

* Bearer (JWT) Authentication (bearerAuth):

```python
import your_api_client
from your_api_client.models.file_upload_response import FileUploadResponse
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
    api_instance = your_api_client.ReceiveFileResourceApi(api_client)
    record = 'record_example' # str | Record Token
    type = 'type_example' # str | File type, supported types: mit (*.hea, *.dat), edf and ishne
    files = None # List[bytes] | 
    name = 'name_example' # str | File name to be uploaded (optional)

    try:
        # ECG File Upload
        api_response = api_instance.receive_file(record, type, files, name=name)
        print("The response of ReceiveFileResourceApi->receive_file:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReceiveFileResourceApi->receive_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **record** | **str**| Record Token | 
 **type** | **str**| File type, supported types: mit (*.hea, *.dat), edf and ishne | 
 **files** | **List[bytes]**|  | 
 **name** | **str**| File name to be uploaded | [optional] 

### Return type

[**FileUploadResponse**](FileUploadResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json, */*

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

