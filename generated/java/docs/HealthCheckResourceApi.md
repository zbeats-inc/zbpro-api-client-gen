# HealthCheckResourceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**healthCheck**](HealthCheckResourceApi.md#healthCheck) | **GET** / |  |


<a id="healthCheck"></a>
# **healthCheck**
> String healthCheck()



### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.HealthCheckResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    HealthCheckResourceApi apiInstance = new HealthCheckResourceApi(defaultClient);
    try {
      String result = apiInstance.healthCheck();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HealthCheckResourceApi#healthCheck");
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

**String**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

