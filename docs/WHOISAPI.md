# \WHOISAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkWhois**](WHOISAPI.md#BulkWhois) | **Post** /v2.0/bulkwhois/live | Bulk WHOIS Lookup
[**WhoisHistory**](WHOISAPI.md#WhoisHistory) | **Get** /v2.0/whois/history | Historical WHOIS records for a domain
[**WhoisLive**](WHOISAPI.md#WhoisLive) | **Get** /v2.0/whois/live | Live WHOIS Lookup
[**WhoisReverse**](WHOISAPI.md#WhoisReverse) | **Get** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword, email, owner or company
[**WhoisReverseCount**](WHOISAPI.md#WhoisReverseCount) | **Get** /v2.0/whois/reverse/count | Count reverse WHOIS matches
[**WhoisReverseV3**](WHOISAPI.md#WhoisReverseV3) | **Get** /v3.0/whois/reverse | Reverse WHOIS lookup by email (v3.0)



## BulkWhois

> BulkWhoisResponse BulkWhois(ctx).BulkWhoisRequest(bulkWhoisRequest).Format(format).Execute()

Bulk WHOIS Lookup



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
	bulkWhoisRequest := *openapiclient.NewBulkWhoisRequest([]string{"DomainNames_example"}) // BulkWhoisRequest | 
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WHOISAPI.BulkWhois(context.Background()).BulkWhoisRequest(bulkWhoisRequest).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WHOISAPI.BulkWhois``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkWhois`: BulkWhoisResponse
	fmt.Fprintf(os.Stdout, "Response from `WHOISAPI.BulkWhois`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBulkWhoisRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkWhoisRequest** | [**BulkWhoisRequest**](BulkWhoisRequest.md) |  | 
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**BulkWhoisResponse**](BulkWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WhoisHistory

> WhoisHistoricalResponse WhoisHistory(ctx).DomainName(domainName).Format(format).Execute()

Historical WHOIS records for a domain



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
	domainName := "whoisfreaks.com" // string | Domain to fetch historical WHOIS records for
	format := "format_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WHOISAPI.WhoisHistory(context.Background()).DomainName(domainName).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WHOISAPI.WhoisHistory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WhoisHistory`: WhoisHistoricalResponse
	fmt.Fprintf(os.Stdout, "Response from `WHOISAPI.WhoisHistory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiWhoisHistoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** | Domain to fetch historical WHOIS records for | 
 **format** | **string** |  | 

### Return type

[**WhoisHistoricalResponse**](WhoisHistoricalResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WhoisLive

> WhoisResponse WhoisLive(ctx).DomainName(domainName).Format(format).Execute()

Live WHOIS Lookup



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
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WHOISAPI.WhoisLive(context.Background()).DomainName(domainName).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WHOISAPI.WhoisLive``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WhoisLive`: WhoisResponse
	fmt.Fprintf(os.Stdout, "Response from `WHOISAPI.WhoisLive`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiWhoisLiveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** |  | 
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**WhoisResponse**](WhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WhoisReverse

> ReverseWhoisResponse WhoisReverse(ctx).Keyword(keyword).Page(page).Format(format).Email(email).Owner(owner).Company(company).Mode(mode).Exact(exact).Execute()

Reverse WHOIS lookup by keyword, email, owner or company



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
	keyword := "whoisfreaks" // string | Domain keyword to search for. Matches every domain that contains it unless exact is true. (optional)
	page := int32(1) // int32 | Page number (optional)
	format := "format_example" // string |  (optional)
	email := "email_example" // string | Email address in the WHOIS record, matched exactly or as a regex. (optional)
	owner := "owner_example" // string | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
	company := "company_example" // string | Company name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
	mode := "mode_example" // string | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant's name, email and company_name. (optional) (default to "default")
	exact := true // bool | Set true to match keyword, owner or company exactly. Defaults to false. (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WHOISAPI.WhoisReverse(context.Background()).Keyword(keyword).Page(page).Format(format).Email(email).Owner(owner).Company(company).Mode(mode).Exact(exact).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WHOISAPI.WhoisReverse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WhoisReverse`: ReverseWhoisResponse
	fmt.Fprintf(os.Stdout, "Response from `WHOISAPI.WhoisReverse`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiWhoisReverseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **string** | Domain keyword to search for. Matches every domain that contains it unless exact is true. | 
 **page** | **int32** | Page number | 
 **format** | **string** |  | 
 **email** | **string** | Email address in the WHOIS record, matched exactly or as a regex. | 
 **owner** | **string** | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | 
 **company** | **string** | Company name in the WHOIS record. Matched as a phrase unless exact is true. | 
 **mode** | **string** | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant&#39;s name, email and company_name. | [default to &quot;default&quot;]
 **exact** | **bool** | Set true to match keyword, owner or company exactly. Defaults to false. | [default to false]

### Return type

[**ReverseWhoisResponse**](ReverseWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WhoisReverseCount

> ReverseWhoisCountResponse WhoisReverseCount(ctx).Keyword(keyword).Email(email).Owner(owner).Company(company).Mode(mode).Exact(exact).Includes(includes).Format(format).Execute()

Count reverse WHOIS matches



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
	keyword := "whoisfreaks" // string | Domain keyword to search for. Matches every domain that contains it unless exact is true. (optional)
	email := "email_example" // string | Email address in the WHOIS record, matched exactly or with * as a wildcard. (optional)
	owner := "owner_example" // string | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
	company := "company_example" // string | Company name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
	mode := "mode_example" // string | Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. (optional) (default to "default")
	exact := true // bool | Set true to match keyword, owner or company exactly. Defaults to false. (optional) (default to false)
	includes := "includes_example" // string | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode=mini. (optional) (default to "registrant")
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WHOISAPI.WhoisReverseCount(context.Background()).Keyword(keyword).Email(email).Owner(owner).Company(company).Mode(mode).Exact(exact).Includes(includes).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WHOISAPI.WhoisReverseCount``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WhoisReverseCount`: ReverseWhoisCountResponse
	fmt.Fprintf(os.Stdout, "Response from `WHOISAPI.WhoisReverseCount`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiWhoisReverseCountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **keyword** | **string** | Domain keyword to search for. Matches every domain that contains it unless exact is true. | 
 **email** | **string** | Email address in the WHOIS record, matched exactly or with * as a wildcard. | 
 **owner** | **string** | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | 
 **company** | **string** | Company name in the WHOIS record. Matched as a phrase unless exact is true. | 
 **mode** | **string** | Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. | [default to &quot;default&quot;]
 **exact** | **bool** | Set true to match keyword, owner or company exactly. Defaults to false. | [default to false]
 **includes** | **string** | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode&#x3D;mini. | [default to &quot;registrant&quot;]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**ReverseWhoisCountResponse**](ReverseWhoisCountResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WhoisReverseV3

> ReverseWhoisV3Response WhoisReverseV3(ctx).Email(email).Includes(includes).PageToken(pageToken).Format(format).Execute()

Reverse WHOIS lookup by email (v3.0)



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
	email := "admin@example.com" // string | Email address to search for, matched exactly or with * as a wildcard.
	includes := "includes_example" // string | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. (optional) (default to "registrant")
	pageToken := "pageToken_example" // string | nextPageToken from the previous response. Leave out for the first page. (optional)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WHOISAPI.WhoisReverseV3(context.Background()).Email(email).Includes(includes).PageToken(pageToken).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WHOISAPI.WhoisReverseV3``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WhoisReverseV3`: ReverseWhoisV3Response
	fmt.Fprintf(os.Stdout, "Response from `WHOISAPI.WhoisReverseV3`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiWhoisReverseV3Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email** | **string** | Email address to search for, matched exactly or with * as a wildcard. | 
 **includes** | **string** | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. | [default to &quot;registrant&quot;]
 **pageToken** | **string** | nextPageToken from the previous response. Leave out for the first page. | 
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**ReverseWhoisV3Response**](ReverseWhoisV3Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

