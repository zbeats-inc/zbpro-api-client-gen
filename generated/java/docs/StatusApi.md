# StatusApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getStatus**](StatusApi.md#getStatus) | **GET** /api/status | Get deployed API identity and availability |


<a id="getStatus"></a>
# **getStatus**
> ApiStatusResponse getStatus()

Get deployed API identity and availability

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.StatusApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    StatusApi apiInstance = new StatusApi(defaultClient);
    try {
      ApiStatusResponse result = apiInstance.getStatus();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StatusApi#getStatus");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ApiStatusResponse**](ApiStatusResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Service is available or degraded |  -  |
| **503** | Service is unavailable |  -  |

