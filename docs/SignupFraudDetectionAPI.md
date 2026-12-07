# \SignupFraudDetectionAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SignupFraudCheck**](SignupFraudDetectionAPI.md#SignupFraudCheck) | **Post** /v1.0/signup/fraud | Signup Fraud Check



## SignupFraudCheck

> SignupFraudResponse SignupFraudCheck(ctx).SignupFraudRequest(signupFraudRequest).Execute()

Signup Fraud Check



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
	signupFraudRequest := *openapiclient.NewSignupFraudRequest("Email_example") // SignupFraudRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SignupFraudDetectionAPI.SignupFraudCheck(context.Background()).SignupFraudRequest(signupFraudRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SignupFraudDetectionAPI.SignupFraudCheck``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SignupFraudCheck`: SignupFraudResponse
	fmt.Fprintf(os.Stdout, "Response from `SignupFraudDetectionAPI.SignupFraudCheck`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSignupFraudCheckRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **signupFraudRequest** | [**SignupFraudRequest**](SignupFraudRequest.md) |  | 

### Return type

[**SignupFraudResponse**](SignupFraudResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

