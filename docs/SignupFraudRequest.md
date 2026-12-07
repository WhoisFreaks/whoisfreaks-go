# SignupFraudRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Email** | **string** | The email address typed into your signup form. An invalid address returns 400 and nothing is checked. | 
**Ip** | Pointer to **string** | The IP address the signup request came from, IPv4 or IPv6. Leave it out to skip the IP checks. Private and reserved IPs are not looked up (private_ip). | [optional] 
**Country** | Pointer to **string** | The country the user gave at signup, as a two-letter ISO 3166-1 code (case-insensitive; XK is accepted and UK is read as GB). When ip is also sent and the IP is in a different country, country_mismatch is added. Any other value returns 400. | [optional] 
**DeepSearch** | Pointer to **bool** | true also validates the mailbox itself for every domain (exists, catch-all, full). Takes up to 15 seconds instead of 5. Well-established providers such as Gmail and Outlook always get the mailbox check. | [optional] [default to false]

## Methods

### NewSignupFraudRequest

`func NewSignupFraudRequest(email string, ) *SignupFraudRequest`

NewSignupFraudRequest instantiates a new SignupFraudRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSignupFraudRequestWithDefaults

`func NewSignupFraudRequestWithDefaults() *SignupFraudRequest`

NewSignupFraudRequestWithDefaults instantiates a new SignupFraudRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEmail

`func (o *SignupFraudRequest) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *SignupFraudRequest) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *SignupFraudRequest) SetEmail(v string)`

SetEmail sets Email field to given value.


### GetIp

`func (o *SignupFraudRequest) GetIp() string`

GetIp returns the Ip field if non-nil, zero value otherwise.

### GetIpOk

`func (o *SignupFraudRequest) GetIpOk() (*string, bool)`

GetIpOk returns a tuple with the Ip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIp

`func (o *SignupFraudRequest) SetIp(v string)`

SetIp sets Ip field to given value.

### HasIp

`func (o *SignupFraudRequest) HasIp() bool`

HasIp returns a boolean if a field has been set.

### GetCountry

`func (o *SignupFraudRequest) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *SignupFraudRequest) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *SignupFraudRequest) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *SignupFraudRequest) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### GetDeepSearch

`func (o *SignupFraudRequest) GetDeepSearch() bool`

GetDeepSearch returns the DeepSearch field if non-nil, zero value otherwise.

### GetDeepSearchOk

`func (o *SignupFraudRequest) GetDeepSearchOk() (*bool, bool)`

GetDeepSearchOk returns a tuple with the DeepSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeepSearch

`func (o *SignupFraudRequest) SetDeepSearch(v bool)`

SetDeepSearch sets DeepSearch field to given value.

### HasDeepSearch

`func (o *SignupFraudRequest) HasDeepSearch() bool`

HasDeepSearch returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


