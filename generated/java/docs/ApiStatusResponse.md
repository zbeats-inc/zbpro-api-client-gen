

# ApiStatusResponse

Identity and customer-facing availability of the deployed API

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**service** | **String** |  |  [optional] |
|**productVersion** | **String** | Version of the complete deployed ZBPro product release |  [optional] |
|**apiVersion** | **String** | Version of the customer-facing API contract defined by the controlled OpenAPI specification |  [optional] |
|**buildIdentifier** | **String** |  |  [optional] |
|**softwareIdentification** | [**SoftwareIdentification**](SoftwareIdentification.md) | Device identification shown on the Primary Device Label; omitted until a Device Identifier is configured for the release |  [optional] |
|**environment** | [**EnvironmentEnum**](#EnvironmentEnum) |  |  [optional] |



## Enum: EnvironmentEnum

| Name | Value |
|---- | -----|
| DEVELOPMENT | &quot;development&quot; |
| VALIDATION | &quot;validation&quot; |
| PRODUCTION | &quot;production&quot; |



