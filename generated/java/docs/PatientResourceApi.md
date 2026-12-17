# PatientResourceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**add**](PatientResourceApi.md#add) | **POST** /api/patient | Create patient |
| [**createPatient**](PatientResourceApi.md#createPatient) | **POST** /api/patient/create | Create patient (alias) |


<a id="add"></a>
# **add**
> Patient add(idempotencyKey, newPatientRequest)

Create patient

Create a new patient

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.PatientResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    PatientResourceApi apiInstance = new PatientResourceApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | 
    NewPatientRequest newPatientRequest = new NewPatientRequest(); // NewPatientRequest | 
    try {
      Patient result = apiInstance.add(idempotencyKey, newPatientRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PatientResourceApi#add");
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
| **newPatientRequest** | [**NewPatientRequest**](NewPatientRequest.md)|  | |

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
| **200** | OK |  -  |

<a id="createPatient"></a>
# **createPatient**
> Patient createPatient(idempotencyKey, newPatientRequest)

Create patient (alias)

Creates a patient record — delegates to POST /patient.

### Example
```java
// Import classes:
import com.yourcompany.client.ApiClient;
import com.yourcompany.client.ApiException;
import com.yourcompany.client.Configuration;
import com.yourcompany.client.auth.*;
import com.yourcompany.client.models.*;
import com.yourcompany.client.api.PatientResourceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: bearerAuth
    HttpBearerAuth bearerAuth = (HttpBearerAuth) defaultClient.getAuthentication("bearerAuth");
    bearerAuth.setBearerToken("BEARER TOKEN");

    PatientResourceApi apiInstance = new PatientResourceApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | 
    NewPatientRequest newPatientRequest = new NewPatientRequest(); // NewPatientRequest | 
    try {
      Patient result = apiInstance.createPatient(idempotencyKey, newPatientRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PatientResourceApi#createPatient");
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
| **newPatientRequest** | [**NewPatientRequest**](NewPatientRequest.md)|  | |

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
| **200** | OK |  -  |

