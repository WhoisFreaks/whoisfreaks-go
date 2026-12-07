# \SSLAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SslLookup**](SSLAPI.md#SslLookup) | **Get** /v1.0/ssl/live | SSL Certificate Lookup
[**SslLookupV2**](SSLAPI.md#SslLookupV2) | **Get** /v2.0/ssl/live | SSL certificate lookup (v2.0)



## SslLookup

> SslResponse SslLookup(ctx).DomainName(domainName).Chain(chain).SslRaw(sslRaw).Format(format).Execute()

SSL Certificate Lookup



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
	domainName := "whoisfreaks.com" // string | 
	chain := true // bool |  (optional) (default to false)
	sslRaw := true // bool |  (optional) (default to false)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SSLAPI.SslLookup(context.Background()).DomainName(domainName).Chain(chain).SslRaw(sslRaw).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SSLAPI.SslLookup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SslLookup`: SslResponse
	fmt.Fprintf(os.Stdout, "Response from `SSLAPI.SslLookup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSslLookupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** |  | 
 **chain** | **bool** |  | [default to false]
 **sslRaw** | **bool** |  | [default to false]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**SslResponse**](SslResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SslLookupV2

> SslResponseV2 SslLookupV2(ctx).DomainName(domainName).Chain(chain).SslRaw(sslRaw).Format(format).Execute()

SSL certificate lookup (v2.0)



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
	domainName := "whoisfreaks.com" // string | Domain to fetch the certificates for
	chain := true // bool | Set true to include the full certificate chain, up to the root. (optional) (default to false)
	sslRaw := true // bool | Set true to include the raw PEM text of the certificates. (optional) (default to false)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SSLAPI.SslLookupV2(context.Background()).DomainName(domainName).Chain(chain).SslRaw(sslRaw).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SSLAPI.SslLookupV2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SslLookupV2`: SslResponseV2
	fmt.Fprintf(os.Stdout, "Response from `SSLAPI.SslLookupV2`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSslLookupV2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** | Domain to fetch the certificates for | 
 **chain** | **bool** | Set true to include the full certificate chain, up to the root. | [default to false]
 **sslRaw** | **bool** | Set true to include the raw PEM text of the certificates. | [default to false]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**SslResponseV2**](SslResponseV2.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

