# \DomainAvailabilityAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkDomainAvailabilityV2**](DomainAvailabilityAPI.md#BulkDomainAvailabilityV2) | **Post** /v2.0/domain/availability | Bulk Domain Availability Check
[**BulkDomainAvailabilityV3**](DomainAvailabilityAPI.md#BulkDomainAvailabilityV3) | **Post** /v3.0/domain/availability | Bulk Domain Availability Check with Lifecycle Stage (v3.0)
[**DomainAvailabilityV2**](DomainAvailabilityAPI.md#DomainAvailabilityV2) | **Get** /v2.0/domain/availability | Domain Availability Check with Suggestions
[**DomainAvailabilityV3**](DomainAvailabilityAPI.md#DomainAvailabilityV3) | **Get** /v3.0/domain/availability | Domain Availability Check with Lifecycle Stage (v3.0)



## BulkDomainAvailabilityV2

> BulkDomainAvailabilityResponse BulkDomainAvailabilityV2(ctx).BulkDomainAvailabilityRequest(bulkDomainAvailabilityRequest).Domain(domain).Format(format).Execute()

Bulk Domain Availability Check



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	bulkDomainAvailabilityRequest := *openapiclient.NewBulkDomainAvailabilityRequest() // BulkDomainAvailabilityRequest | 
	domain := "google.com" // string | Required for TLD-mode bulk check (base domain). (optional)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DomainAvailabilityAPI.BulkDomainAvailabilityV2(context.Background()).BulkDomainAvailabilityRequest(bulkDomainAvailabilityRequest).Domain(domain).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DomainAvailabilityAPI.BulkDomainAvailabilityV2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkDomainAvailabilityV2`: BulkDomainAvailabilityResponse
	fmt.Fprintf(os.Stdout, "Response from `DomainAvailabilityAPI.BulkDomainAvailabilityV2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBulkDomainAvailabilityV2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkDomainAvailabilityRequest** | [**BulkDomainAvailabilityRequest**](BulkDomainAvailabilityRequest.md) |  | 
 **domain** | **string** | Required for TLD-mode bulk check (base domain). | 
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**BulkDomainAvailabilityResponse**](BulkDomainAvailabilityResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkDomainAvailabilityV3

> BulkDomainAvailabilityResponseV3 BulkDomainAvailabilityV3(ctx).BulkDomainAvailabilityRequest(bulkDomainAvailabilityRequest).Domain(domain).Format(format).Execute()

Bulk Domain Availability Check with Lifecycle Stage (v3.0)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	bulkDomainAvailabilityRequest := *openapiclient.NewBulkDomainAvailabilityRequest() // BulkDomainAvailabilityRequest | 
	domain := "whoisfreaks.com" // string | Required for TLD-mode bulk check (base domain). (optional)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DomainAvailabilityAPI.BulkDomainAvailabilityV3(context.Background()).BulkDomainAvailabilityRequest(bulkDomainAvailabilityRequest).Domain(domain).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DomainAvailabilityAPI.BulkDomainAvailabilityV3``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkDomainAvailabilityV3`: BulkDomainAvailabilityResponseV3
	fmt.Fprintf(os.Stdout, "Response from `DomainAvailabilityAPI.BulkDomainAvailabilityV3`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBulkDomainAvailabilityV3Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkDomainAvailabilityRequest** | [**BulkDomainAvailabilityRequest**](BulkDomainAvailabilityRequest.md) |  | 
 **domain** | **string** | Required for TLD-mode bulk check (base domain). | 
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**BulkDomainAvailabilityResponseV3**](BulkDomainAvailabilityResponseV3.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DomainAvailabilityV2

> DomainAvailabilityResponse DomainAvailabilityV2(ctx).Domain(domain).Sug(sug).Count(count).Format(format).Execute()

Domain Availability Check with Suggestions



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	domain := "google.com" // string | The domain name to check
	sug := true // bool | Whether to return TLD suggestions alongside the queried domain. (optional) (default to false)
	count := int32(56) // int32 | Number of TLD suggestions to return when sug=true. Maximum is 100. (optional) (default to 5)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DomainAvailabilityAPI.DomainAvailabilityV2(context.Background()).Domain(domain).Sug(sug).Count(count).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DomainAvailabilityAPI.DomainAvailabilityV2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DomainAvailabilityV2`: DomainAvailabilityResponse
	fmt.Fprintf(os.Stdout, "Response from `DomainAvailabilityAPI.DomainAvailabilityV2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDomainAvailabilityV2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string** | The domain name to check | 
 **sug** | **bool** | Whether to return TLD suggestions alongside the queried domain. | [default to false]
 **count** | **int32** | Number of TLD suggestions to return when sug&#x3D;true. Maximum is 100. | [default to 5]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**DomainAvailabilityResponse**](DomainAvailabilityResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DomainAvailabilityV3

> DomainAvailabilityResponseV3 DomainAvailabilityV3(ctx).Domain(domain).Sug(sug).Count(count).Format(format).Execute()

Domain Availability Check with Lifecycle Stage (v3.0)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	domain := "whoisfreaks.com" // string | The domain name to check
	sug := true // bool | Whether to return TLD suggestions alongside the queried domain. (optional) (default to false)
	count := int32(56) // int32 | Number of TLD suggestions to return when sug=true, from 5 to 100. A value below 5 is treated as 5. (optional) (default to 5)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DomainAvailabilityAPI.DomainAvailabilityV3(context.Background()).Domain(domain).Sug(sug).Count(count).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DomainAvailabilityAPI.DomainAvailabilityV3``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DomainAvailabilityV3`: DomainAvailabilityResponseV3
	fmt.Fprintf(os.Stdout, "Response from `DomainAvailabilityAPI.DomainAvailabilityV3`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDomainAvailabilityV3Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string** | The domain name to check | 
 **sug** | **bool** | Whether to return TLD suggestions alongside the queried domain. | [default to false]
 **count** | **int32** | Number of TLD suggestions to return when sug&#x3D;true, from 5 to 100. A value below 5 is treated as 5. | [default to 5]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**DomainAvailabilityResponseV3**](DomainAvailabilityResponseV3.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

