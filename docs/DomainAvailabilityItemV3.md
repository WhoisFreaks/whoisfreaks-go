# DomainAvailabilityItemV3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | Pointer to **string** |  | [optional] 
**Availability** | Pointer to **string** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] 
**Status** | Pointer to **bool** | Bulk checks only. Whether this domain&#39;s result was fetched. | [optional] 
**LifecycleStage** | Pointer to **string** | UNAVAILABLE domains only. Where the domain is in its lifecycle, read from its live WHOIS record: registered (within its registration period), expired (past its expiry date, in the registrar&#39;s grace period), redemption (deleted by the registrar, still restorable for a fee), pending_delete (no longer restorable, deleted by the registry within about 5 days) or restricted (reserved, blocked or not open for registration). | [optional] 
**ExpiryDate** | Pointer to **string** | UNAVAILABLE domains only. The expiry date from the live WHOIS record (the registry&#39;s when the registrar gives none). Left out when the record has none. | [optional] 
**DomainStatus** | Pointer to **[]string** | UNAVAILABLE domains only. The record&#39;s status codes, registrar and registry together, in lower case (clienttransferprohibited, redemptionperiod, pendingdelete). | [optional] 
**Message** | Pointer to **string** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] 

## Methods

### NewDomainAvailabilityItemV3

`func NewDomainAvailabilityItemV3() *DomainAvailabilityItemV3`

NewDomainAvailabilityItemV3 instantiates a new DomainAvailabilityItemV3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDomainAvailabilityItemV3WithDefaults

`func NewDomainAvailabilityItemV3WithDefaults() *DomainAvailabilityItemV3`

NewDomainAvailabilityItemV3WithDefaults instantiates a new DomainAvailabilityItemV3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *DomainAvailabilityItemV3) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *DomainAvailabilityItemV3) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *DomainAvailabilityItemV3) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *DomainAvailabilityItemV3) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetAvailability

`func (o *DomainAvailabilityItemV3) GetAvailability() string`

GetAvailability returns the Availability field if non-nil, zero value otherwise.

### GetAvailabilityOk

`func (o *DomainAvailabilityItemV3) GetAvailabilityOk() (*string, bool)`

GetAvailabilityOk returns a tuple with the Availability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailability

`func (o *DomainAvailabilityItemV3) SetAvailability(v string)`

SetAvailability sets Availability field to given value.

### HasAvailability

`func (o *DomainAvailabilityItemV3) HasAvailability() bool`

HasAvailability returns a boolean if a field has been set.

### GetStatus

`func (o *DomainAvailabilityItemV3) GetStatus() bool`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DomainAvailabilityItemV3) GetStatusOk() (*bool, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DomainAvailabilityItemV3) SetStatus(v bool)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *DomainAvailabilityItemV3) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetLifecycleStage

`func (o *DomainAvailabilityItemV3) GetLifecycleStage() string`

GetLifecycleStage returns the LifecycleStage field if non-nil, zero value otherwise.

### GetLifecycleStageOk

`func (o *DomainAvailabilityItemV3) GetLifecycleStageOk() (*string, bool)`

GetLifecycleStageOk returns a tuple with the LifecycleStage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLifecycleStage

`func (o *DomainAvailabilityItemV3) SetLifecycleStage(v string)`

SetLifecycleStage sets LifecycleStage field to given value.

### HasLifecycleStage

`func (o *DomainAvailabilityItemV3) HasLifecycleStage() bool`

HasLifecycleStage returns a boolean if a field has been set.

### GetExpiryDate

`func (o *DomainAvailabilityItemV3) GetExpiryDate() string`

GetExpiryDate returns the ExpiryDate field if non-nil, zero value otherwise.

### GetExpiryDateOk

`func (o *DomainAvailabilityItemV3) GetExpiryDateOk() (*string, bool)`

GetExpiryDateOk returns a tuple with the ExpiryDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiryDate

`func (o *DomainAvailabilityItemV3) SetExpiryDate(v string)`

SetExpiryDate sets ExpiryDate field to given value.

### HasExpiryDate

`func (o *DomainAvailabilityItemV3) HasExpiryDate() bool`

HasExpiryDate returns a boolean if a field has been set.

### GetDomainStatus

`func (o *DomainAvailabilityItemV3) GetDomainStatus() []string`

GetDomainStatus returns the DomainStatus field if non-nil, zero value otherwise.

### GetDomainStatusOk

`func (o *DomainAvailabilityItemV3) GetDomainStatusOk() (*[]string, bool)`

GetDomainStatusOk returns a tuple with the DomainStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainStatus

`func (o *DomainAvailabilityItemV3) SetDomainStatus(v []string)`

SetDomainStatus sets DomainStatus field to given value.

### HasDomainStatus

`func (o *DomainAvailabilityItemV3) HasDomainStatus() bool`

HasDomainStatus returns a boolean if a field has been set.

### GetMessage

`func (o *DomainAvailabilityItemV3) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *DomainAvailabilityItemV3) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *DomainAvailabilityItemV3) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *DomainAvailabilityItemV3) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


