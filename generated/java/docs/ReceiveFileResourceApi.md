# ReceiveFileResourceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**receiveFile**](ReceiveFileResourceApi.md#receiveFile) | **POST** /api/file | ECG File Upload |


<a id="receiveFile"></a>
# **receiveFile**
> FileUploadResponse receiveFile(record, type, files, name)

ECG File Upload

Uploads one or more ECG data files to a record. Supported formats: MIT-BIH (*.hea, *.dat), EDF (*.edf), and ISHNE. The request supports both application/octet-stream and multipart/form-data content types.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.ReceiveFileResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    ReceiveFileResourceApi apiInstance = new ReceiveFileResourceApi(defaultClient);
    String record = "record_example"; // String | Record Token
    String type = "type_example"; // String | File type, supported types: mit (*.hea, *.dat), edf and ishne
    List<File> files = Arrays.asList(); // List<File> | 
    String name = "name_example"; // String | File name to be uploaded
    try {
      FileUploadResponse result = apiInstance.receiveFile(record, type, files, name);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReceiveFileResourceApi#receiveFile");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **record** | **String**| Record Token | |
| **type** | **String**| File type, supported types: mit (*.hea, *.dat), edf and ishne | |
| **files** | **List&lt;File&gt;**|  | |
| **name** | **String**| File name to be uploaded | [optional] |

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
| **200** | OK |  -  |

