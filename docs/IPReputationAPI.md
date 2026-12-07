# \IPReputationAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkIpReputation**](IPReputationAPI.md#BulkIpReputation) | **Post** /v1.0/security | Bulk IP Reputation
[**BulkIpReputationV2**](IPReputationAPI.md#BulkIpReputationV2) | **Post** /v2.0/security | Bulk IP Reputation (v2.0)
[**IpReputation**](IPReputationAPI.md#IpReputation) | **Get** /v1.0/security | IP Reputation Lookup
[**IpReputationV2**](IPReputationAPI.md#IpReputationV2) | **Get** /v2.0/security | IP Reputation Lookup (v2.0)



## BulkIpReputation

> []IpReputationResponse BulkIpReputation(ctx).BulkGeolocationRequest(bulkGeolocationRequest).Execute()

Bulk IP Reputation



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
	bulkGeolocationRequest := *openapiclient.NewBulkGeolocationRequest([]string{"Ips_example"}) // BulkGeolocationRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IPReputationAPI.BulkIpReputation(context.Background()).BulkGeolocationRequest(bulkGeolocationRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IPReputationAPI.BulkIpReputation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkIpReputation`: []IpReputationResponse
	fmt.Fprintf(os.Stdout, "Response from `IPReputationAPI.BulkIpReputation`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBulkIpReputationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkGeolocationRequest** | [**BulkGeolocationRequest**](BulkGeolocationRequest.md) |  | 

### Return type

[**[]IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkIpReputationV2

> []IpReputationResponse BulkIpReputationV2(ctx).BulkIpReputationV2Request(bulkIpReputationV2Request).Execute()

Bulk IP Reputation (v2.0)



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
	bulkIpReputationV2Request := *openapiclient.NewBulkIpReputationV2Request([]string{"Ips_example"}) // BulkIpReputationV2Request | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IPReputationAPI.BulkIpReputationV2(context.Background()).BulkIpReputationV2Request(bulkIpReputationV2Request).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IPReputationAPI.BulkIpReputationV2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkIpReputationV2`: []IpReputationResponse
	fmt.Fprintf(os.Stdout, "Response from `IPReputationAPI.BulkIpReputationV2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBulkIpReputationV2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkIpReputationV2Request** | [**BulkIpReputationV2Request**](BulkIpReputationV2Request.md) |  | 

### Return type

[**[]IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## IpReputation

> IpReputationResponse IpReputation(ctx).Ip(ip).Execute()

IP Reputation Lookup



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
	ip := "8.8.8.8" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IPReputationAPI.IpReputation(context.Background()).Ip(ip).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IPReputationAPI.IpReputation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `IpReputation`: IpReputationResponse
	fmt.Fprintf(os.Stdout, "Response from `IPReputationAPI.IpReputation`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiIpReputationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip** | **string** |  | 

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## IpReputationV2

> IpReputationResponse IpReputationV2(ctx).Ip(ip).Execute()

IP Reputation Lookup (v2.0)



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
	ip := "8.8.8.8" // string | IP address to look up.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.IPReputationAPI.IpReputationV2(context.Background()).Ip(ip).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `IPReputationAPI.IpReputationV2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `IpReputationV2`: IpReputationResponse
	fmt.Fprintf(os.Stdout, "Response from `IPReputationAPI.IpReputationV2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiIpReputationV2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip** | **string** | IP address to look up. | 

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

