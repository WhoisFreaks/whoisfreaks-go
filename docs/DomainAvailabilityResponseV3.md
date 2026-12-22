# DomainAvailabilityResponseV3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | Pointer to **string** |  | [optional] 
**Availability** | Pointer to **string** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] 
**LifecycleStage** | Pointer to **string** | UNAVAILABLE domains only: registered, expired, redemption, pending_delete or restricted. See DomainAvailabilityItemV3. | [optional] 
**ExpiryDate** | Pointer to **string** | UNAVAILABLE domains only. The expiry date from the live WHOIS record. | [optional] 
**DomainStatus** | Pointer to **[]string** | UNAVAILABLE domains only. The record&#39;s status codes, in lower case. | [optional] 
**Message** | Pointer to **string** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] 
**DomainAvailableResponse** | Pointer to [**[]DomainAvailabilityItemV3**](DomainAvailabilityItemV3.md) | Returned instead of domain and availability when sug&#x3D;true. | [optional] 

## Methods

### NewDomainAvailabilityResponseV3

`func NewDomainAvailabilityResponseV3() *DomainAvailabilityResponseV3`

NewDomainAvailabilityResponseV3 instantiates a new DomainAvailabilityResponseV3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDomainAvailabilityResponseV3WithDefaults

`func NewDomainAvailabilityResponseV3WithDefaults() *DomainAvailabilityResponseV3`

NewDomainAvailabilityResponseV3WithDefaults instantiates a new DomainAvailabilityResponseV3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *DomainAvailabilityResponseV3) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *DomainAvailabilityResponseV3) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *DomainAvailabilityResponseV3) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *DomainAvailabilityResponseV3) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetAvailability

`func (o *DomainAvailabilityResponseV3) GetAvailability() string`

GetAvailability returns the Availability field if non-nil, zero value otherwise.

### GetAvailabilityOk

`func (o *DomainAvailabilityResponseV3) GetAvailabilityOk() (*string, bool)`

GetAvailabilityOk returns a tuple with the Availability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailability

`func (o *DomainAvailabilityResponseV3) SetAvailability(v string)`

SetAvailability sets Availability field to given value.

### HasAvailability

`func (o *DomainAvailabilityResponseV3) HasAvailability() bool`

HasAvailability returns a boolean if a field has been set.

### GetLifecycleStage

`func (o *DomainAvailabilityResponseV3) GetLifecycleStage() string`

GetLifecycleStage returns the LifecycleStage field if non-nil, zero value otherwise.

### GetLifecycleStageOk

`func (o *DomainAvailabilityResponseV3) GetLifecycleStageOk() (*string, bool)`

GetLifecycleStageOk returns a tuple with the LifecycleStage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLifecycleStage

`func (o *DomainAvailabilityResponseV3) SetLifecycleStage(v string)`

SetLifecycleStage sets LifecycleStage field to given value.

### HasLifecycleStage

`func (o *DomainAvailabilityResponseV3) HasLifecycleStage() bool`

HasLifecycleStage returns a boolean if a field has been set.

### GetExpiryDate

`func (o *DomainAvailabilityResponseV3) GetExpiryDate() string`

GetExpiryDate returns the ExpiryDate field if non-nil, zero value otherwise.

### GetExpiryDateOk

`func (o *DomainAvailabilityResponseV3) GetExpiryDateOk() (*string, bool)`

GetExpiryDateOk returns a tuple with the ExpiryDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiryDate

`func (o *DomainAvailabilityResponseV3) SetExpiryDate(v string)`

SetExpiryDate sets ExpiryDate field to given value.

### HasExpiryDate

`func (o *DomainAvailabilityResponseV3) HasExpiryDate() bool`

HasExpiryDate returns a boolean if a field has been set.

### GetDomainStatus

`func (o *DomainAvailabilityResponseV3) GetDomainStatus() []string`

GetDomainStatus returns the DomainStatus field if non-nil, zero value otherwise.

### GetDomainStatusOk

`func (o *DomainAvailabilityResponseV3) GetDomainStatusOk() (*[]string, bool)`

GetDomainStatusOk returns a tuple with the DomainStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainStatus

`func (o *DomainAvailabilityResponseV3) SetDomainStatus(v []string)`

SetDomainStatus sets DomainStatus field to given value.

### HasDomainStatus

`func (o *DomainAvailabilityResponseV3) HasDomainStatus() bool`

HasDomainStatus returns a boolean if a field has been set.

### GetMessage

`func (o *DomainAvailabilityResponseV3) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *DomainAvailabilityResponseV3) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *DomainAvailabilityResponseV3) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *DomainAvailabilityResponseV3) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetDomainAvailableResponse

`func (o *DomainAvailabilityResponseV3) GetDomainAvailableResponse() []DomainAvailabilityItemV3`

GetDomainAvailableResponse returns the DomainAvailableResponse field if non-nil, zero value otherwise.

### GetDomainAvailableResponseOk

`func (o *DomainAvailabilityResponseV3) GetDomainAvailableResponseOk() (*[]DomainAvailabilityItemV3, bool)`

GetDomainAvailableResponseOk returns a tuple with the DomainAvailableResponse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainAvailableResponse

`func (o *DomainAvailabilityResponseV3) SetDomainAvailableResponse(v []DomainAvailabilityItemV3)`

SetDomainAvailableResponse sets DomainAvailableResponse field to given value.

### HasDomainAvailableResponse

`func (o *DomainAvailabilityResponseV3) HasDomainAvailableResponse() bool`

HasDomainAvailableResponse returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


