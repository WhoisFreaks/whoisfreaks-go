# \DatabasesStreamingAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**StreamDomainerCctld**](DatabasesStreamingAPI.md#StreamDomainerCctld) | **Get** /v3.3/stream/domainer/cctld | Stream newly registered ccTLD domains (CSV)
[**StreamDomainerCctldCleaned**](DatabasesStreamingAPI.md#StreamDomainerCctldCleaned) | **Get** /v3.3/stream/domainer/cctld/cleaned | Stream cleaned newly registered ccTLD domains (CSV)
[**StreamDomainerCctldCleanedEmail**](DatabasesStreamingAPI.md#StreamDomainerCctldCleanedEmail) | **Get** /v3.3/stream/domainer/cctld/cleaned/email | Stream cleaned newly registered ccTLD domains with an email (CSV)
[**StreamDomainerCctldCleanedPhone**](DatabasesStreamingAPI.md#StreamDomainerCctldCleanedPhone) | **Get** /v3.3/stream/domainer/cctld/cleaned/phone | Stream cleaned newly registered ccTLD domains with a phone (CSV)
[**StreamDomainerCctldCleanedSample**](DatabasesStreamingAPI.md#StreamDomainerCctldCleanedSample) | **Get** /v3.3/stream/domainer/sample/cctld/cleaned | Stream a sample of cleaned newly registered ccTLD domains (CSV)
[**StreamDomainerCctldSample**](DatabasesStreamingAPI.md#StreamDomainerCctldSample) | **Get** /v3.3/stream/domainer/sample/cctld | Stream a sample of newly registered ccTLD domains (CSV)
[**StreamDomainerDropped**](DatabasesStreamingAPI.md#StreamDomainerDropped) | **Get** /v3.3/stream/domainer/dropped | Stream dropped domains (CSV)
[**StreamDomainerDroppedBacklinks**](DatabasesStreamingAPI.md#StreamDomainerDroppedBacklinks) | **Get** /v3.3/stream/domainer/dropped/backlinks | Stream dropped domains with backlinks (CSV)
[**StreamDomainerDroppedBacklinksSample**](DatabasesStreamingAPI.md#StreamDomainerDroppedBacklinksSample) | **Get** /v3.3/stream/domainer/sample/dropped/backlinks | Stream a sample of dropped domains with backlinks (CSV)
[**StreamDomainerDroppedSample**](DatabasesStreamingAPI.md#StreamDomainerDroppedSample) | **Get** /v3.3/stream/domainer/sample/dropped | Stream a sample of dropped domains (CSV)
[**StreamDomainerExpired**](DatabasesStreamingAPI.md#StreamDomainerExpired) | **Get** /v3.3/stream/domainer/expired | Stream expiring domains (CSV)
[**StreamDomainerExpiredCleaned**](DatabasesStreamingAPI.md#StreamDomainerExpiredCleaned) | **Get** /v3.3/stream/domainer/expired/cleaned | Stream cleaned expiring domains (CSV)
[**StreamDomainerExpiredCleanedEmail**](DatabasesStreamingAPI.md#StreamDomainerExpiredCleanedEmail) | **Get** /v3.3/stream/domainer/expired/cleaned/email | Stream cleaned expiring domains with an email (CSV)
[**StreamDomainerExpiredCleanedPhone**](DatabasesStreamingAPI.md#StreamDomainerExpiredCleanedPhone) | **Get** /v3.3/stream/domainer/expired/cleaned/phone | Stream cleaned expiring domains with a phone (CSV)
[**StreamDomainerExpiredCleanedSample**](DatabasesStreamingAPI.md#StreamDomainerExpiredCleanedSample) | **Get** /v3.3/stream/domainer/sample/expired/cleaned | Stream a sample of cleaned expiring domains (CSV)
[**StreamDomainerExpiredSample**](DatabasesStreamingAPI.md#StreamDomainerExpiredSample) | **Get** /v3.3/stream/domainer/sample/expired | Stream a sample of expiring domains (CSV)
[**StreamDomainerGtld**](DatabasesStreamingAPI.md#StreamDomainerGtld) | **Get** /v3.3/stream/domainer/gtld | Stream newly registered gTLD domains (CSV)
[**StreamDomainerGtldCleaned**](DatabasesStreamingAPI.md#StreamDomainerGtldCleaned) | **Get** /v3.3/stream/domainer/gtld/cleaned | Stream cleaned newly registered gTLD domains (CSV)
[**StreamDomainerGtldCleanedEmail**](DatabasesStreamingAPI.md#StreamDomainerGtldCleanedEmail) | **Get** /v3.3/stream/domainer/gtld/cleaned/email | Stream cleaned newly registered gTLD domains with an email (CSV)
[**StreamDomainerGtldCleanedPhone**](DatabasesStreamingAPI.md#StreamDomainerGtldCleanedPhone) | **Get** /v3.3/stream/domainer/gtld/cleaned/phone | Stream cleaned newly registered gTLD domains with a phone (CSV)
[**StreamDomainerGtldCleanedSample**](DatabasesStreamingAPI.md#StreamDomainerGtldCleanedSample) | **Get** /v3.3/stream/domainer/sample/gtld/cleaned | Stream a sample of cleaned newly registered gTLD domains (CSV)
[**StreamDomainerGtldSample**](DatabasesStreamingAPI.md#StreamDomainerGtldSample) | **Get** /v3.3/stream/domainer/sample/gtld | Stream a sample of newly registered gTLD domains (CSV)
[**StreamThreatFeedMalware**](DatabasesStreamingAPI.md#StreamThreatFeedMalware) | **Get** /v3.4/stream/threat-feed/malware | Stream the daily malware threat feed (CSV)
[**StreamThreatFeedMalwareSample**](DatabasesStreamingAPI.md#StreamThreatFeedMalwareSample) | **Get** /v3.4/stream/threat-feed/malware/sample | Stream a sample of the malware threat feed (CSV)
[**StreamThreatFeedPhishing**](DatabasesStreamingAPI.md#StreamThreatFeedPhishing) | **Get** /v3.4/stream/threat-feed/phishing | Stream the daily phishing threat feed (CSV)
[**StreamThreatFeedPhishingSample**](DatabasesStreamingAPI.md#StreamThreatFeedPhishingSample) | **Get** /v3.4/stream/threat-feed/phishing/sample | Stream a sample of the phishing threat feed (CSV)
[**StreamThreatFeedSpam**](DatabasesStreamingAPI.md#StreamThreatFeedSpam) | **Get** /v3.4/stream/threat-feed/spam | Stream the daily spam threat feed (CSV)
[**StreamThreatFeedSpamSample**](DatabasesStreamingAPI.md#StreamThreatFeedSpamSample) | **Get** /v3.4/stream/threat-feed/spam/sample | Stream a sample of the spam threat feed (CSV)



## StreamDomainerCctld

> string StreamDomainerCctld(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream newly registered ccTLD domains (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerCctld(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerCctld``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerCctld`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerCctld`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerCctldRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerCctldCleaned

> string StreamDomainerCctldCleaned(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned newly registered ccTLD domains (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerCctldCleaned(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerCctldCleaned``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerCctldCleaned`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerCctldCleaned`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerCctldCleanedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerCctldCleanedEmail

> string StreamDomainerCctldCleanedEmail(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned newly registered ccTLD domains with an email (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerCctldCleanedEmail(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerCctldCleanedEmail``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerCctldCleanedEmail`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerCctldCleanedEmail`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerCctldCleanedEmailRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerCctldCleanedPhone

> string StreamDomainerCctldCleanedPhone(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned newly registered ccTLD domains with a phone (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerCctldCleanedPhone(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerCctldCleanedPhone``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerCctldCleanedPhone`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerCctldCleanedPhone`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerCctldCleanedPhoneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerCctldCleanedSample

> string StreamDomainerCctldCleanedSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of cleaned newly registered ccTLD domains (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerCctldCleanedSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerCctldCleanedSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerCctldCleanedSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerCctldCleanedSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerCctldCleanedSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerCctldSample

> string StreamDomainerCctldSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of newly registered ccTLD domains (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerCctldSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerCctldSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerCctldSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerCctldSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerCctldSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerDropped

> string StreamDomainerDropped(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream dropped domains (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerDropped(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerDropped``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerDropped`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerDropped`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerDroppedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerDroppedBacklinks

> string StreamDomainerDroppedBacklinks(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream dropped domains with backlinks (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerDroppedBacklinks(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerDroppedBacklinks``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerDroppedBacklinks`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerDroppedBacklinks`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerDroppedBacklinksRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerDroppedBacklinksSample

> string StreamDomainerDroppedBacklinksSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of dropped domains with backlinks (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerDroppedBacklinksSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerDroppedBacklinksSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerDroppedBacklinksSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerDroppedBacklinksSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerDroppedBacklinksSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerDroppedSample

> string StreamDomainerDroppedSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of dropped domains (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerDroppedSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerDroppedSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerDroppedSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerDroppedSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerDroppedSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerExpired

> string StreamDomainerExpired(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream expiring domains (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerExpired(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerExpired``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerExpired`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerExpired`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerExpiredRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerExpiredCleaned

> string StreamDomainerExpiredCleaned(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned expiring domains (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerExpiredCleaned(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerExpiredCleaned``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerExpiredCleaned`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerExpiredCleaned`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerExpiredCleanedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerExpiredCleanedEmail

> string StreamDomainerExpiredCleanedEmail(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned expiring domains with an email (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerExpiredCleanedEmail(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerExpiredCleanedEmail``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerExpiredCleanedEmail`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerExpiredCleanedEmail`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerExpiredCleanedEmailRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerExpiredCleanedPhone

> string StreamDomainerExpiredCleanedPhone(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned expiring domains with a phone (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerExpiredCleanedPhone(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerExpiredCleanedPhone``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerExpiredCleanedPhone`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerExpiredCleanedPhone`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerExpiredCleanedPhoneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerExpiredCleanedSample

> string StreamDomainerExpiredCleanedSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of cleaned expiring domains (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerExpiredCleanedSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerExpiredCleanedSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerExpiredCleanedSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerExpiredCleanedSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerExpiredCleanedSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerExpiredSample

> string StreamDomainerExpiredSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of expiring domains (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerExpiredSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerExpiredSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerExpiredSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerExpiredSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerExpiredSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerGtld

> string StreamDomainerGtld(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream newly registered gTLD domains (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerGtld(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerGtld``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerGtld`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerGtld`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerGtldRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerGtldCleaned

> string StreamDomainerGtldCleaned(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned newly registered gTLD domains (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerGtldCleaned(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerGtldCleaned``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerGtldCleaned`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerGtldCleaned`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerGtldCleanedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerGtldCleanedEmail

> string StreamDomainerGtldCleanedEmail(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned newly registered gTLD domains with an email (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerGtldCleanedEmail(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerGtldCleanedEmail``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerGtldCleanedEmail`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerGtldCleanedEmail`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerGtldCleanedEmailRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerGtldCleanedPhone

> string StreamDomainerGtldCleanedPhone(ctx).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream cleaned newly registered gTLD domains with a phone (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerGtldCleanedPhone(context.Background()).Date(date).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerGtldCleanedPhone``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerGtldCleanedPhone`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerGtldCleanedPhone`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerGtldCleanedPhoneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerGtldCleanedSample

> string StreamDomainerGtldCleanedSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of cleaned newly registered gTLD domains (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerGtldCleanedSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerGtldCleanedSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerGtldCleanedSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerGtldCleanedSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerGtldCleanedSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamDomainerGtldSample

> string StreamDomainerGtldSample(ctx).Whois(whois).Offset(offset).Limit(limit).Execute()

Stream a sample of newly registered gTLD domains (CSV)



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
	whois := true // bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamDomainerGtldSample(context.Background()).Whois(whois).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamDomainerGtldSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamDomainerGtldSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamDomainerGtldSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamDomainerGtldSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **whois** | **bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [default to false]
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamThreatFeedMalware

> string StreamThreatFeedMalware(ctx).Date(date).Offset(offset).Limit(limit).Execute()

Stream the daily malware threat feed (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamThreatFeedMalware(context.Background()).Date(date).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamThreatFeedMalware``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamThreatFeedMalware`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamThreatFeedMalware`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamThreatFeedMalwareRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamThreatFeedMalwareSample

> string StreamThreatFeedMalwareSample(ctx).Offset(offset).Limit(limit).Execute()

Stream a sample of the malware threat feed (CSV)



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
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamThreatFeedMalwareSample(context.Background()).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamThreatFeedMalwareSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamThreatFeedMalwareSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamThreatFeedMalwareSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamThreatFeedMalwareSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamThreatFeedPhishing

> string StreamThreatFeedPhishing(ctx).Date(date).Offset(offset).Limit(limit).Execute()

Stream the daily phishing threat feed (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamThreatFeedPhishing(context.Background()).Date(date).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamThreatFeedPhishing``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamThreatFeedPhishing`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamThreatFeedPhishing`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamThreatFeedPhishingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamThreatFeedPhishingSample

> string StreamThreatFeedPhishingSample(ctx).Offset(offset).Limit(limit).Execute()

Stream a sample of the phishing threat feed (CSV)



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
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamThreatFeedPhishingSample(context.Background()).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamThreatFeedPhishingSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamThreatFeedPhishingSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamThreatFeedPhishingSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamThreatFeedPhishingSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamThreatFeedSpam

> string StreamThreatFeedSpam(ctx).Date(date).Offset(offset).Limit(limit).Execute()

Stream the daily spam threat feed (CSV)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/WhoisFreaks/whoisfreaks-go"
)

func main() {
	date := time.Now() // string | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamThreatFeedSpam(context.Background()).Date(date).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamThreatFeedSpam``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamThreatFeedSpam`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamThreatFeedSpam`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamThreatFeedSpamRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date** | **string** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StreamThreatFeedSpamSample

> string StreamThreatFeedSpamSample(ctx).Offset(offset).Limit(limit).Execute()

Stream a sample of the spam threat feed (CSV)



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
	offset := int64(0) // int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
	limit := int64(100) // int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DatabasesStreamingAPI.StreamThreatFeedSpamSample(context.Background()).Offset(offset).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DatabasesStreamingAPI.StreamThreatFeedSpamSample``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StreamThreatFeedSpamSample`: string
	fmt.Fprintf(os.Stdout, "Response from `DatabasesStreamingAPI.StreamThreatFeedSpamSample`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiStreamThreatFeedSpamSampleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | 
 **limit** | **int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | 

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

