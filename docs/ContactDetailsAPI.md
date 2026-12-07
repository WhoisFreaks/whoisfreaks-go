# \ContactDetailsAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ContactDetails**](ContactDetailsAPI.md#ContactDetails) | **Get** /v1.0/contact-details | Contact Details Lookup



## ContactDetails

> ContactDetailsResponse ContactDetails(ctx).DomainName(domainName).Type_(type_).Page(page).Execute()

Contact Details Lookup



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
	domainName := "cloudflare.com" // string | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record.
	type_ := "type__example" // string | Returns only that type (any case), best first, with only that type's total. Leave it out to get all three types in one list, with a total for each. (optional)
	page := int32(56) // int32 | Page number, starting at 1. Each page holds up to 100 contacts. (optional) (default to 1)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ContactDetailsAPI.ContactDetails(context.Background()).DomainName(domainName).Type_(type_).Page(page).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ContactDetailsAPI.ContactDetails``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ContactDetails`: ContactDetailsResponse
	fmt.Fprintf(os.Stdout, "Response from `ContactDetailsAPI.ContactDetails`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiContactDetailsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record. | 
 **type_** | **string** | Returns only that type (any case), best first, with only that type&#39;s total. Leave it out to get all three types in one list, with a total for each. | 
 **page** | **int32** | Page number, starting at 1. Each page holds up to 100 contacts. | [default to 1]

### Return type

[**ContactDetailsResponse**](ContactDetailsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

