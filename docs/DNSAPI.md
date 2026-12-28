# \DNSAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DnsBulk**](DNSAPI.md#DnsBulk) | **Post** /v2.0/dns/bulk/live | Bulk DNS Lookup
[**DnsHistorical**](DNSAPI.md#DnsHistorical) | **Get** /v2.0/dns/historical | Historical DNS Lookup
[**DnsHistoricalV22**](DNSAPI.md#DnsHistoricalV22) | **Get** /v2.2/dns/historical | Historical DNS Lookup (v2.2)
[**DnsHistoricalV23**](DNSAPI.md#DnsHistoricalV23) | **Get** /v2.3/dns/historical | Historical DNS Lookup (v2.3)
[**DnsHistoricalV24**](DNSAPI.md#DnsHistoricalV24) | **Get** /v2.4/dns/historical | Historical DNS Lookup (v2.4)
[**DnsLive**](DNSAPI.md#DnsLive) | **Get** /v2.0/dns/live | Live DNS Lookup
[**DnsReverse**](DNSAPI.md#DnsReverse) | **Get** /v2.1/dns/reverse | Reverse DNS Lookup
[**DnsReverseV22**](DNSAPI.md#DnsReverseV22) | **Get** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2)
[**DnsReverseV23**](DNSAPI.md#DnsReverseV23) | **Get** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3)
[**DnsReverseV24**](DNSAPI.md#DnsReverseV24) | **Get** /v2.4/dns/reverse | Reverse DNS Lookup (v2.4)



## DnsBulk

> BulkDnsResponse DnsBulk(ctx).Type_(type_).DnsBulkRequest(dnsBulkRequest).Format(format).CnameDepth(cnameDepth).IsAuthoritative(isAuthoritative).Execute()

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
	type_ := "A,MX,TXT" // string | 
	dnsBulkRequest := *openapiclient.NewDnsBulkRequest() // DnsBulkRequest | 
	format := "format_example" // string |  (optional) (default to "json")
	cnameDepth := int32(56) // int32 | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative=true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth. (optional) (default to 0)
	isAuthoritative := true // bool | Set true to read the records from each zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database. (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsBulk(context.Background()).Type_(type_).DnsBulkRequest(dnsBulkRequest).Format(format).CnameDepth(cnameDepth).IsAuthoritative(isAuthoritative).Execute()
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
 **type_** | **string** |  | 
 **dnsBulkRequest** | [**DnsBulkRequest**](DnsBulkRequest.md) |  | 
 **format** | **string** |  | [default to &quot;json&quot;]
 **cnameDepth** | **int32** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative&#x3D;true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth. | [default to 0]
 **isAuthoritative** | **bool** | Set true to read the records from each zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database. | [default to false]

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
	type_ := "A,MX,TXT" // string | 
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
 **type_** | **string** |  | 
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
	type_ := "A,MX,TXT" // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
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
 **type_** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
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
	type_ := "A,MX,TXT" // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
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
 **type_** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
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


## DnsHistoricalV24

> HistoricalDnsResponseV24 DnsHistoricalV24(ctx).DomainName(domainName).Type_(type_).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()

Historical DNS Lookup (v2.4)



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
	type_ := "A,MX,TXT" // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
	page := int32(1) // int32 | Page of results to return. Defaults to 1. (optional) (default to 1)
	sort := "sort_example" // string | Sort direction. Omit to leave the results unsorted. (optional)
	sortBy := "sortBy_example" // string | Field to sort on. Only applies when sort is given. (optional) (default to "lastSeen")
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsHistoricalV24(context.Background()).DomainName(domainName).Type_(type_).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsHistoricalV24``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsHistoricalV24`: HistoricalDnsResponseV24
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsHistoricalV24`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsHistoricalV24Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **string** | Domain to look up. | 
 **type_** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
 **page** | **int32** | Page of results to return. Defaults to 1. | [default to 1]
 **sort** | **string** | Sort direction. Omit to leave the results unsorted. | 
 **sortBy** | **string** | Field to sort on. Only applies when sort is given. | [default to &quot;lastSeen&quot;]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**HistoricalDnsResponseV24**](HistoricalDnsResponseV24.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DnsLive

> DnsResponse DnsLive(ctx).Type_(type_).DomainName(domainName).IpAddress(ipAddress).Format(format).CnameDepth(cnameDepth).RelativeRecords(relativeRecords).IsAuthoritative(isAuthoritative).Execute()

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
	type_ := "A,MX,TXT" // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
	domainName := "whoisfreaks.com" // string |  (optional)
	ipAddress := "8.8.8.8" // string | Use for PTR lookups (optional)
	format := "format_example" // string |  (optional) (default to "json")
	cnameDepth := int32(1) // int32 | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords=false or isAuthoritative=true to leave them out. (optional) (default to 0)
	relativeRecords := true // bool | Keeps the records picked up for other names along the way, such as a CNAME target's own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way. (optional) (default to true)
	isAuthoritative := true // bool | Set true to read the records from the zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database. (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsLive(context.Background()).Type_(type_).DomainName(domainName).IpAddress(ipAddress).Format(format).CnameDepth(cnameDepth).RelativeRecords(relativeRecords).IsAuthoritative(isAuthoritative).Execute()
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
 **type_** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
 **domainName** | **string** |  | 
 **ipAddress** | **string** | Use for PTR lookups | 
 **format** | **string** |  | [default to &quot;json&quot;]
 **cnameDepth** | **int32** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords&#x3D;false or isAuthoritative&#x3D;true to leave them out. | [default to 0]
 **relativeRecords** | **bool** | Keeps the records picked up for other names along the way, such as a CNAME target&#39;s own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way. | [default to true]
 **isAuthoritative** | **bool** | Set true to read the records from the zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database. | [default to false]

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
	value := "8.8.8.8" // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
 **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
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
	value := "8.8.8.8" // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
 **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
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
	value := "8.8.8.8" // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
 **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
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


## DnsReverseV24

> ReverseDnsResponseV24 DnsReverseV24(ctx).Value(value).Type_(type_).Exact(exact).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()

Reverse DNS Lookup (v2.4)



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
	value := "8.8.8.8" // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
	type_ := "type__example" // string | DNS record type to search by.
	exact := true // bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
	page := int32(1) // int32 | Page of results to return. Defaults to 1. (optional) (default to 1)
	sort := "sort_example" // string | Sort direction. Omit to leave the results unsorted. (optional)
	sortBy := "sortBy_example" // string | Field to sort on. Only applies when sort is given. (optional) (default to "lastSeen")
	format := "format_example" // string |  (optional) (default to "json")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DNSAPI.DnsReverseV24(context.Background()).Value(value).Type_(type_).Exact(exact).Page(page).Sort(sort).SortBy(sortBy).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DNSAPI.DnsReverseV24``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DnsReverseV24`: ReverseDnsResponseV24
	fmt.Fprintf(os.Stdout, "Response from `DNSAPI.DnsReverseV24`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDnsReverseV24Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
 **type_** | **string** | DNS record type to search by. | 
 **exact** | **bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [default to false]
 **page** | **int32** | Page of results to return. Defaults to 1. | [default to 1]
 **sort** | **string** | Sort direction. Omit to leave the results unsorted. | 
 **sortBy** | **string** | Field to sort on. Only applies when sort is given. | [default to &quot;lastSeen&quot;]
 **format** | **string** |  | [default to &quot;json&quot;]

### Return type

[**ReverseDnsResponseV24**](ReverseDnsResponseV24.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

