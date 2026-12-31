# \TyposquattingAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SubdomainTyposquatting**](TyposquattingAPI.md#SubdomainTyposquatting) | **Get** /v3.0/subdomains/typos | Subdomain Typosquatting Lookup
[**Typosquatting**](TyposquattingAPI.md#Typosquatting) | **Get** /v3.0/domain/typos | Typosquatting Lookup
[**TyposquattingV31**](TyposquattingAPI.md#TyposquattingV31) | **Get** /v3.1/domain/typos | Typosquatting Lookup with Variant Type (v3.1)



## SubdomainTyposquatting

> TyposquatSubdomainsResponse SubdomainTyposquatting(ctx).Keyword(keyword).Pattern(pattern).PageToken(pageToken).FetchSize(fetchSize).Execute()

Subdomain Typosquatting Lookup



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
	keyword := "paypal" // string | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. (optional)
	pattern := "paypa*" // string | Wildcard search string, where '*' matches any characters and '?' matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. (optional)
	pageToken := "pageToken_example" // string | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. (optional)
	fetchSize := int32(56) // int32 | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. (optional) (default to 100)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TyposquattingAPI.SubdomainTyposquatting(context.Background()).Keyword(keyword).Pattern(pattern).PageToken(pageToken).FetchSize(fetchSize).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TyposquattingAPI.SubdomainTyposquatting``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SubdomainTyposquatting`: TyposquatSubdomainsResponse
	fmt.Fprintf(os.Stdout, "Response from `TyposquattingAPI.SubdomainTyposquatting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSubdomainTyposquattingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **string** | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. | 
 **pattern** | **string** | Wildcard search string, where &#39;*&#39; matches any characters and &#39;?&#39; matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. | 
 **pageToken** | **string** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. | 
 **fetchSize** | **int32** | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. | [default to 100]

### Return type

[**TyposquatSubdomainsResponse**](TyposquatSubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Typosquatting

> TyposquattingResponse Typosquatting(ctx).Keyword(keyword).Pattern(pattern).PageToken(pageToken).IncludeCombos(includeCombos).Execute()

Typosquatting Lookup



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
	keyword := "whoisfreaks" // string |  (optional)
	pattern := "whois*" // string |  (optional)
	pageToken := "pageToken_example" // string |  (optional)
	includeCombos := true // bool | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TyposquattingAPI.Typosquatting(context.Background()).Keyword(keyword).Pattern(pattern).PageToken(pageToken).IncludeCombos(includeCombos).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TyposquattingAPI.Typosquatting``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Typosquatting`: TyposquattingResponse
	fmt.Fprintf(os.Stdout, "Response from `TyposquattingAPI.Typosquatting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiTyposquattingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **string** |  | 
 **pattern** | **string** |  | 
 **pageToken** | **string** |  | 
 **includeCombos** | **bool** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [default to false]

### Return type

[**TyposquattingResponse**](TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TyposquattingV31

> TyposquattingResponseV31 TyposquattingV31(ctx).Keyword(keyword).Pattern(pattern).PageToken(pageToken).IncludeCombos(includeCombos).Execute()

Typosquatting Lookup with Variant Type (v3.1)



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
	keyword := "whoisfreaks" // string | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both. (optional)
	pattern := "whois*" // string | Wildcard search string, where '*' matches any characters. Pass either keyword or pattern, not both. (optional)
	pageToken := "pageToken_example" // string | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it. (optional)
	includeCombos := true // bool | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TyposquattingAPI.TyposquattingV31(context.Background()).Keyword(keyword).Pattern(pattern).PageToken(pageToken).IncludeCombos(includeCombos).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TyposquattingAPI.TyposquattingV31``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TyposquattingV31`: TyposquattingResponseV31
	fmt.Fprintf(os.Stdout, "Response from `TyposquattingAPI.TyposquattingV31`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiTyposquattingV31Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **string** | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both. | 
 **pattern** | **string** | Wildcard search string, where &#39;*&#39; matches any characters. Pass either keyword or pattern, not both. | 
 **pageToken** | **string** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it. | 
 **includeCombos** | **bool** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [default to false]

### Return type

[**TyposquattingResponseV31**](TyposquattingResponseV31.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

