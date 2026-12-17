# RecordResourceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**addNewRecord**](RecordResourceApi.md#addNewRecord) | **POST** /api/record | Create record |
| [**createStudy**](RecordResourceApi.md#createStudy) | **POST** /api/study/create | Create study record (alias) |
| [**studyStatus**](RecordResourceApi.md#studyStatus) | **GET** /api/study/status | Get study status |


<a id="addNewRecord"></a>
# **addNewRecord**
> Record addNewRecord(idempotencyKey, newRecordRequest)

Create record

Create a new study record for the authenticated user.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.RecordResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    RecordResourceApi apiInstance = new RecordResourceApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | 
    NewRecordRequest newRecordRequest = new NewRecordRequest(); // NewRecordRequest | 
    try {
      Record result = apiInstance.addNewRecord(idempotencyKey, newRecordRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecordResourceApi#addNewRecord");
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
| **idempotencyKey** | **String**|  | |
| **newRecordRequest** | [**NewRecordRequest**](NewRecordRequest.md)|  | |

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
| **200** | OK |  -  |

<a id="createStudy"></a>
# **createStudy**
> Record createStudy(idempotencyKey, newRecordRequest)

Create study record (alias)

Creates a study record — identical to POST /record.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.RecordResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    RecordResourceApi apiInstance = new RecordResourceApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | 
    NewRecordRequest newRecordRequest = new NewRecordRequest(); // NewRecordRequest | 
    try {
      Record result = apiInstance.createStudy(idempotencyKey, newRecordRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecordResourceApi#createStudy");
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
| **idempotencyKey** | **String**|  | |
| **newRecordRequest** | [**NewRecordRequest**](NewRecordRequest.md)|  | |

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
| **200** | OK |  -  |

<a id="studyStatus"></a>
# **studyStatus**
> RecordStatusResponse studyStatus(record)

Get study status

Check and return the study record status for the supplied record token.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.RecordResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    RecordResourceApi apiInstance = new RecordResourceApi(defaultClient);
    String record = "record_example"; // String | Record token (query parameter 'record')
    try {
      RecordStatusResponse result = apiInstance.studyStatus(record);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling RecordResourceApi#studyStatus");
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
| **record** | **String**| Record token (query parameter &#39;record&#39;) | |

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
| **200** | OK |  -  |

