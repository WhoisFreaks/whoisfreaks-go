# TyposquatSubdomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Subdomain** | Pointer to **string** | The matching hostname. | [optional] 
**Domain** | Pointer to **string** | The registrable domain the subdomain belongs to. | [optional] 
**Status** | Pointer to **string** | Whether the subdomain is still resolving. | [optional] 
**FirstSeen** | Pointer to **string** | Date the subdomain was first seen, in YYYY-MM-DD format. | [optional] 
**LastSeen** | Pointer to **string** | Date the subdomain was last seen, in YYYY-MM-DD format. | [optional] 
**InactiveFrom** | Pointer to **string** | Date the subdomain stopped resolving, absent while it is active. | [optional] 

## Methods

### NewTyposquatSubdomain

`func NewTyposquatSubdomain() *TyposquatSubdomain`

NewTyposquatSubdomain instantiates a new TyposquatSubdomain object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTyposquatSubdomainWithDefaults

`func NewTyposquatSubdomainWithDefaults() *TyposquatSubdomain`

NewTyposquatSubdomainWithDefaults instantiates a new TyposquatSubdomain object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSubdomain

`func (o *TyposquatSubdomain) GetSubdomain() string`

GetSubdomain returns the Subdomain field if non-nil, zero value otherwise.

### GetSubdomainOk

`func (o *TyposquatSubdomain) GetSubdomainOk() (*string, bool)`

GetSubdomainOk returns a tuple with the Subdomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubdomain

`func (o *TyposquatSubdomain) SetSubdomain(v string)`

SetSubdomain sets Subdomain field to given value.

### HasSubdomain

`func (o *TyposquatSubdomain) HasSubdomain() bool`

HasSubdomain returns a boolean if a field has been set.

### GetDomain

`func (o *TyposquatSubdomain) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *TyposquatSubdomain) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *TyposquatSubdomain) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *TyposquatSubdomain) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetStatus

`func (o *TyposquatSubdomain) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *TyposquatSubdomain) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *TyposquatSubdomain) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *TyposquatSubdomain) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetFirstSeen

`func (o *TyposquatSubdomain) GetFirstSeen() string`

GetFirstSeen returns the FirstSeen field if non-nil, zero value otherwise.

### GetFirstSeenOk

`func (o *TyposquatSubdomain) GetFirstSeenOk() (*string, bool)`

GetFirstSeenOk returns a tuple with the FirstSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeen

`func (o *TyposquatSubdomain) SetFirstSeen(v string)`

SetFirstSeen sets FirstSeen field to given value.

### HasFirstSeen

`func (o *TyposquatSubdomain) HasFirstSeen() bool`

HasFirstSeen returns a boolean if a field has been set.

### GetLastSeen

`func (o *TyposquatSubdomain) GetLastSeen() string`

GetLastSeen returns the LastSeen field if non-nil, zero value otherwise.

### GetLastSeenOk

`func (o *TyposquatSubdomain) GetLastSeenOk() (*string, bool)`

GetLastSeenOk returns a tuple with the LastSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeen

`func (o *TyposquatSubdomain) SetLastSeen(v string)`

SetLastSeen sets LastSeen field to given value.

### HasLastSeen

`func (o *TyposquatSubdomain) HasLastSeen() bool`

HasLastSeen returns a boolean if a field has been set.

### GetInactiveFrom

`func (o *TyposquatSubdomain) GetInactiveFrom() string`

GetInactiveFrom returns the InactiveFrom field if non-nil, zero value otherwise.

### GetInactiveFromOk

`func (o *TyposquatSubdomain) GetInactiveFromOk() (*string, bool)`

GetInactiveFromOk returns a tuple with the InactiveFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInactiveFrom

`func (o *TyposquatSubdomain) SetInactiveFrom(v string)`

SetInactiveFrom sets InactiveFrom field to given value.

### HasInactiveFrom

`func (o *TyposquatSubdomain) HasInactiveFrom() bool`

HasInactiveFrom returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


