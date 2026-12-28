# DnsEntryV24

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | Pointer to **string** |  | [optional] 
**IpAddress** | Pointer to **string** |  | [optional] 
**FirstSeen** | Pointer to **NullableString** | Earliest firstSeen among dnsRecords (yyyy-MM-dd). null when none of them has one | [optional] 
**LastSeen** | Pointer to **string** | Latest lastSeen among dnsRecords (yyyy-MM-dd) | [optional] 
**Status** | Pointer to **bool** |  | [optional] 
**DomainRegistered** | Pointer to **bool** |  | [optional] 
**DnsTypes** | Pointer to **map[string]interface{}** |  | [optional] 
**DnsRecords** | Pointer to [**[]DnsRecordV24**](DnsRecordV24.md) |  | [optional] 

## Methods

### NewDnsEntryV24

`func NewDnsEntryV24() *DnsEntryV24`

NewDnsEntryV24 instantiates a new DnsEntryV24 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDnsEntryV24WithDefaults

`func NewDnsEntryV24WithDefaults() *DnsEntryV24`

NewDnsEntryV24WithDefaults instantiates a new DnsEntryV24 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomainName

`func (o *DnsEntryV24) GetDomainName() string`

GetDomainName returns the DomainName field if non-nil, zero value otherwise.

### GetDomainNameOk

`func (o *DnsEntryV24) GetDomainNameOk() (*string, bool)`

GetDomainNameOk returns a tuple with the DomainName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainName

`func (o *DnsEntryV24) SetDomainName(v string)`

SetDomainName sets DomainName field to given value.

### HasDomainName

`func (o *DnsEntryV24) HasDomainName() bool`

HasDomainName returns a boolean if a field has been set.

### GetIpAddress

`func (o *DnsEntryV24) GetIpAddress() string`

GetIpAddress returns the IpAddress field if non-nil, zero value otherwise.

### GetIpAddressOk

`func (o *DnsEntryV24) GetIpAddressOk() (*string, bool)`

GetIpAddressOk returns a tuple with the IpAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpAddress

`func (o *DnsEntryV24) SetIpAddress(v string)`

SetIpAddress sets IpAddress field to given value.

### HasIpAddress

`func (o *DnsEntryV24) HasIpAddress() bool`

HasIpAddress returns a boolean if a field has been set.

### GetFirstSeen

`func (o *DnsEntryV24) GetFirstSeen() string`

GetFirstSeen returns the FirstSeen field if non-nil, zero value otherwise.

### GetFirstSeenOk

`func (o *DnsEntryV24) GetFirstSeenOk() (*string, bool)`

GetFirstSeenOk returns a tuple with the FirstSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeen

`func (o *DnsEntryV24) SetFirstSeen(v string)`

SetFirstSeen sets FirstSeen field to given value.

### HasFirstSeen

`func (o *DnsEntryV24) HasFirstSeen() bool`

HasFirstSeen returns a boolean if a field has been set.

### SetFirstSeenNil

`func (o *DnsEntryV24) SetFirstSeenNil(b bool)`

 SetFirstSeenNil sets the value for FirstSeen to be an explicit nil

### UnsetFirstSeen
`func (o *DnsEntryV24) UnsetFirstSeen()`

UnsetFirstSeen ensures that no value is present for FirstSeen, not even an explicit nil
### GetLastSeen

`func (o *DnsEntryV24) GetLastSeen() string`

GetLastSeen returns the LastSeen field if non-nil, zero value otherwise.

### GetLastSeenOk

`func (o *DnsEntryV24) GetLastSeenOk() (*string, bool)`

GetLastSeenOk returns a tuple with the LastSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeen

`func (o *DnsEntryV24) SetLastSeen(v string)`

SetLastSeen sets LastSeen field to given value.

### HasLastSeen

`func (o *DnsEntryV24) HasLastSeen() bool`

HasLastSeen returns a boolean if a field has been set.

### GetStatus

`func (o *DnsEntryV24) GetStatus() bool`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DnsEntryV24) GetStatusOk() (*bool, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DnsEntryV24) SetStatus(v bool)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *DnsEntryV24) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDomainRegistered

`func (o *DnsEntryV24) GetDomainRegistered() bool`

GetDomainRegistered returns the DomainRegistered field if non-nil, zero value otherwise.

### GetDomainRegisteredOk

`func (o *DnsEntryV24) GetDomainRegisteredOk() (*bool, bool)`

GetDomainRegisteredOk returns a tuple with the DomainRegistered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainRegistered

`func (o *DnsEntryV24) SetDomainRegistered(v bool)`

SetDomainRegistered sets DomainRegistered field to given value.

### HasDomainRegistered

`func (o *DnsEntryV24) HasDomainRegistered() bool`

HasDomainRegistered returns a boolean if a field has been set.

### GetDnsTypes

`func (o *DnsEntryV24) GetDnsTypes() map[string]interface{}`

GetDnsTypes returns the DnsTypes field if non-nil, zero value otherwise.

### GetDnsTypesOk

`func (o *DnsEntryV24) GetDnsTypesOk() (*map[string]interface{}, bool)`

GetDnsTypesOk returns a tuple with the DnsTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTypes

`func (o *DnsEntryV24) SetDnsTypes(v map[string]interface{})`

SetDnsTypes sets DnsTypes field to given value.

### HasDnsTypes

`func (o *DnsEntryV24) HasDnsTypes() bool`

HasDnsTypes returns a boolean if a field has been set.

### GetDnsRecords

`func (o *DnsEntryV24) GetDnsRecords() []DnsRecordV24`

GetDnsRecords returns the DnsRecords field if non-nil, zero value otherwise.

### GetDnsRecordsOk

`func (o *DnsEntryV24) GetDnsRecordsOk() (*[]DnsRecordV24, bool)`

GetDnsRecordsOk returns a tuple with the DnsRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsRecords

`func (o *DnsEntryV24) SetDnsRecords(v []DnsRecordV24)`

SetDnsRecords sets DnsRecords field to given value.

### HasDnsRecords

`func (o *DnsEntryV24) HasDnsRecords() bool`

HasDnsRecords returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


