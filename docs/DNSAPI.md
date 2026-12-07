# \DNSAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DnsBulk**](DNSAPI.md#DnsBulk) | **Post** /v2.0/dns/bulk/live | Bulk DNS Lookup
[**DnsHistorical**](DNSAPI.md#DnsHistorical) | **Get** /v2.0/dns/historical | Historical DNS Lookup
[**DnsHistoricalV22**](DNSAPI.md#DnsHistoricalV22) | **Get** /v2.2/dns/historical | Historical DNS Lookup (v2.2)
[**DnsHistoricalV23**](DNSAPI.md#DnsHistoricalV23) | **Get** /v2.3/dns/historical | Historical DNS Lookup (v2.3)
[**DnsLive**](DNSAPI.md#DnsLive) | **Get** /v2.0/dns/live | Live DNS Lookup
[**DnsReverse**](DNSAPI.md#DnsReverse) | **Get** /v2.1/dns/reverse | Reverse DNS Lookup
[**DnsReverseV22**](DNSAPI.md#DnsReverseV22) | **Get** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2)
[**DnsReverseV23**](DNSAPI.md#DnsReverseV23) | **Get** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3)



## DnsBulk

> BulkDnsResponse DnsBulk(ctx).Type_(type_).DnsBulkRequest(dnsBulkRequest).Format(format).Execute()

Bulk DNS Lookup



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
	type_ := "A,MX,TXT" // string |  (default to "all")
	dnsBulkRequest := *openapiclient.NewDnsBulkRequest() // DnsBulkRequest | 
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsBulk(context.Background()).Type_(type_).DnsBulkRequest(dnsBulkRequest).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsBulk``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsBulk`: BulkDnsResponse
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsBulk`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsBulkRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type_** | **string** |  | [default to &quot;all&quot;]
 **dnsBulkRequest** | [**DnsBulkRequest**](DnsBulkRequest.md) |  | 
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**BulkDnsResponse**](BulkDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsHistorical

> HistoricalDnsResponse DnsHistorical(ctx).DomainName(domainName).Type_(type_).Page(page).Format(format).Execute()

Historical DNS Lookup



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
	type_ := "A,MX,TXT" // string |  (default to "all")
	page := int32(1) // int32 |  (optional) (default to 1)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsHistorical(context.Background()).DomainName(domainName).Type_(type_).Page(page).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsHistorical``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsHistorical`: HistoricalDnsResponse
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsHistorical`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsHistoricalRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** |  | 
 **type_** | **string** |  | [default to &quot;all&quot;]
 **page** | **int32** |  | [default to 1]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**HistoricalDnsResponse**](HistoricalDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsHistoricalV22

> HistoricalDnsResponseV22 DnsHistoricalV22(ctx).DomainName(domainName).Type_(type_).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()

Historical DNS Lookup (v2.2)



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
	domainName := "whoisfreaks.com" // string | Domain to look up.
	type_ := "A,MX,TXT" // string | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. (default to "all")
	page := int32(1) // int32 | Page of results to return. Defaults to 1. (optional) (default to 1)
	sort := "sort_example" // string | Sort direction. Omit to leave the results unsorted. (optional)
	sortBy := "sortBy_example" // string | Field to sort on. Only applies when sort is given. (optional) (default to "lastSeen")
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsHistoricalV22(context.Background()).DomainName(domainName).Type_(type_).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsHistoricalV22``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsHistoricalV22`: HistoricalDnsResponseV22
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsHistoricalV22`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsHistoricalV22Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** | Domain to look up. | 
 **type_** | **string** | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &quot;all&quot;]
 **page** | **int32** | Page of results to return. Defaults to 1. | [default to 1]
 **sort** | **string** | Sort direction. Omit to leave the results unsorted. | 
 **sortBy** | **string** | Field to sort on. Only applies when sort is given. | [default to &quot;lastSeen&quot;]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsHistoricalV23

> HistoricalDnsResponseV22 DnsHistoricalV23(ctx).DomainName(domainName).Type_(type_).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()

Historical DNS Lookup (v2.3)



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
	domainName := "whoisfreaks.com" // string | Domain to look up.
	type_ := "A,MX,TXT" // string | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. (default to "all")
	page := int32(1) // int32 | Page of results to return. Defaults to 1. (optional) (default to 1)
	sort := "sort_example" // string | Sort direction. Omit to leave the results unsorted. (optional)
	sortBy := "sortBy_example" // string | Field to sort on. Only applies when sort is given. (optional) (default to "lastSeen")
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsHistoricalV23(context.Background()).DomainName(domainName).Type_(type_).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsHistoricalV23``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsHistoricalV23`: HistoricalDnsResponseV22
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsHistoricalV23`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsHistoricalV23Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** | Domain to look up. | 
 **type_** | **string** | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &quot;all&quot;]
 **page** | **int32** | Page of results to return. Defaults to 1. | [default to 1]
 **sort** | **string** | Sort direction. Omit to leave the results unsorted. | 
 **sortBy** | **string** | Field to sort on. Only applies when sort is given. | [default to &quot;lastSeen&quot;]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsLive

> DnsResponse DnsLive(ctx).Type_(type_).DomainName(domainName).IpAddress(ipAddress).Format(format).Execute()

Live DNS Lookup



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
	type_ := "A,MX,TXT" // string | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME (default to "all")
	domainName := "whoisfreaks.com" // string |  (optional)
	ipAddress := "8.8.8.8" // string | Use for PTR lookups (optional)
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsLive(context.Background()).Type_(type_).DomainName(domainName).IpAddress(ipAddress).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsLive``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsLive`: DnsResponse
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsLive`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsLiveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type_** | **string** | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME | [default to &quot;all&quot;]
 **domainName** | **string** |  | 
 **ipAddress** | **string** | Use for PTR lookups | 
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**DnsResponse**](DnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsReverse

> ReverseDnsResponse DnsReverse(ctx).Value(value).Type_(type_).Exact(exact).Page(page).Format(format).Sort(sort).Execute()

Reverse DNS Lookup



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
	value := "8.8.8.8" // string | IP, CIDR, or record value
	type_ := "type__example" // string | 
	exact := true // bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
	page := int32(1) // int32 |  (optional) (default to 1)
	format := "format_example" // string |  (optional) (default to "json")
	sort := "sort_example" // string | Sort direction. Omit to leave the results unsorted. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsReverse(context.Background()).Value(value).Type_(type_).Exact(exact).Page(page).Format(format).Sort(sort).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsReverse``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsReverse`: ReverseDnsResponse
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsReverse`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsReverseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **value** | **string** | IP, CIDR, or record value | 
 **type_** | **string** |  | 
 **exact** | **bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [default to false]
 **page** | **int32** |  | [default to 1]
 **format** | **string** |  | [default to &quot;json&quot;]
 **sort** | **string** | Sort direction. Omit to leave the results unsorted. | 

### Return type

[**ReverseDnsResponse**](ReverseDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsReverseV22

> ReverseDnsResponseV22 DnsReverseV22(ctx).Value(value).Type_(type_).Exact(exact).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()

Reverse DNS Lookup (v2.2)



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
	value := "8.8.8.8" // string | IP, CIDR, or record value
	type_ := "type__example" // string | DNS record type to search by.
	exact := true // bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
	page := int32(1) // int32 | Page of results to return. Defaults to 1. (optional) (default to 1)
	sort := "sort_example" // string | Sort direction. Omit to leave the results unsorted. (optional)
	sortBy := "sortBy_example" // string | Field to sort on. Only applies when sort is given. (optional) (default to "lastSeen")
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsReverseV22(context.Background()).Value(value).Type_(type_).Exact(exact).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsReverseV22``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsReverseV22`: ReverseDnsResponseV22
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsReverseV22`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsReverseV22Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **value** | **string** | IP, CIDR, or record value | 
 **type_** | **string** | DNS record type to search by. | 
 **exact** | **bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [default to false]
 **page** | **int32** | Page of results to return. Defaults to 1. | [default to 1]
 **sort** | **string** | Sort direction. Omit to leave the results unsorted. | 
 **sortBy** | **string** | Field to sort on. Only applies when sort is given. | [default to &quot;lastSeen&quot;]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**ReverseDnsResponseV22**](ReverseDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsReverseV23

> ReverseDnsResponseV23 DnsReverseV23(ctx).Value(value).Type_(type_).Exact(exact).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()

Reverse DNS Lookup (v2.3)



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
	value := "8.8.8.8" // string | IP, CIDR, or record value
	type_ := "type__example" // string | DNS record type to search by.
	exact := true // bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
	page := int32(1) // int32 | Page of results to return. Defaults to 1. (optional) (default to 1)
	sort := "sort_example" // string | Sort direction. Omit to leave the results unsorted. (optional)
	sortBy := "sortBy_example" // string | Field to sort on. Only applies when sort is given. (optional) (default to "lastSeen")
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsReverseV23(context.Background()).Value(value).Type_(type_).Exact(exact).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsReverseV23``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsReverseV23`: ReverseDnsResponseV23
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsReverseV23`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsReverseV23Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **value** | **string** | IP, CIDR, or record value | 
 **type_** | **string** | DNS record type to search by. | 
 **exact** | **bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [default to false]
 **page** | **int32** | Page of results to return. Defaults to 1. | [default to 1]
 **sort** | **string** | Sort direction. Omit to leave the results unsorted. | 
 **sortBy** | **string** | Field to sort on. Only applies when sort is given. | [default to &quot;lastSeen&quot;]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**ReverseDnsResponseV23**](ReverseDnsResponseV23.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

