# ReportResourceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getPdf**](ReportResourceApi.md#getPdf) | **GET** /api/report/pdf | Get PDF report |
| [**getReportObjects**](ReportResourceApi.md#getReportObjects) | **GET** /api/report/objects | Get report objects |
| [**getReportResult**](ReportResourceApi.md#getReportResult) | **GET** /api/report/result | Get report result |


<a id="getPdf"></a>
# **getPdf**
> File getPdf(record)

Get PDF report

Get the released PDF report for a record.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.ReportResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    ReportResourceApi apiInstance = new ReportResourceApi(defaultClient);
    String record = "record_example"; // String | Record token
    try {
      File result = apiInstance.getPdf(record);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReportResourceApi#getPdf");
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
| **record** | **String**| Record token | |

### Return type

[**File**](File.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pdf

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

<a id="getReportObjects"></a>
# **getReportObjects**
> ReportObjectsResponse getReportObjects(record)

Get report objects

Return approved report-supporting ECG strips, graph datasets, summaries, annotations, and findings when configured.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.ReportResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    ReportResourceApi apiInstance = new ReportResourceApi(defaultClient);
    String record = "record_example"; // String | Record token
    try {
      ReportObjectsResponse result = apiInstance.getReportObjects(record);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReportResourceApi#getReportObjects");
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
| **record** | **String**| Record token | |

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
| **200** | OK |  -  |

<a id="getReportResult"></a>
# **getReportResult**
> ReportResultResponse getReportResult(record)

Get report result

Return structured automated-analysis results when the applicable processing status permits retrieval.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.ReportResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    ReportResourceApi apiInstance = new ReportResourceApi(defaultClient);
    String record = "record_example"; // String | Record token
    try {
      ReportResultResponse result = apiInstance.getReportResult(record);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReportResourceApi#getReportResult");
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
| **record** | **String**| Record token | |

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
| **200** | OK |  -  |

