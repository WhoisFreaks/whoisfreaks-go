# DnsEntryV22

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | Pointer to **string** |  | [optional] 
**IpAddress** | Pointer to **string** |  | [optional] 
**FirstSeen** | Pointer to **string** | Date the record was first observed (yyyy-MM-dd) | [optional] 
**LastSeen** | Pointer to **string** | Date the record was last observed (yyyy-MM-dd) | [optional] 
**Status** | Pointer to **bool** |  | [optional] 
**DomainRegistered** | Pointer to **bool** |  | [optional] 
**DnsTypes** | Pointer to **map[string]interface{}** |  | [optional] 
**DnsRecords** | Pointer to [**[]DnsRecord**](DnsRecord.md) |  | [optional] 

## Methods

### NewDnsEntryV22

`func NewDnsEntryV22() *DnsEntryV22`

NewDnsEntryV22 instantiates a new DnsEntryV22 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDnsEntryV22WithDefaults

`func NewDnsEntryV22WithDefaults() *DnsEntryV22`

NewDnsEntryV22WithDefaults instantiates a new DnsEntryV22 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomainName

`func (o *DnsEntryV22) GetDomainName() string`

GetDomainName returns the DomainName field if non-nil, zero value otherwise.

### GetDomainNameOk

`func (o *DnsEntryV22) GetDomainNameOk() (*string, bool)`

GetDomainNameOk returns a tuple with the DomainName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainName

`func (o *DnsEntryV22) SetDomainName(v string)`

SetDomainName sets DomainName field to given value.

### HasDomainName

`func (o *DnsEntryV22) HasDomainName() bool`

HasDomainName returns a boolean if a field has been set.

### GetIpAddress

`func (o *DnsEntryV22) GetIpAddress() string`

GetIpAddress returns the IpAddress field if non-nil, zero value otherwise.

### GetIpAddressOk

`func (o *DnsEntryV22) GetIpAddressOk() (*string, bool)`

GetIpAddressOk returns a tuple with the IpAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpAddress

`func (o *DnsEntryV22) SetIpAddress(v string)`

SetIpAddress sets IpAddress field to given value.

### HasIpAddress

`func (o *DnsEntryV22) HasIpAddress() bool`

HasIpAddress returns a boolean if a field has been set.

### GetFirstSeen

`func (o *DnsEntryV22) GetFirstSeen() string`

GetFirstSeen returns the FirstSeen field if non-nil, zero value otherwise.

### GetFirstSeenOk

`func (o *DnsEntryV22) GetFirstSeenOk() (*string, bool)`

GetFirstSeenOk returns a tuple with the FirstSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeen

`func (o *DnsEntryV22) SetFirstSeen(v string)`

SetFirstSeen sets FirstSeen field to given value.

### HasFirstSeen

`func (o *DnsEntryV22) HasFirstSeen() bool`

HasFirstSeen returns a boolean if a field has been set.

### GetLastSeen

`func (o *DnsEntryV22) GetLastSeen() string`

GetLastSeen returns the LastSeen field if non-nil, zero value otherwise.

### GetLastSeenOk

`func (o *DnsEntryV22) GetLastSeenOk() (*string, bool)`

GetLastSeenOk returns a tuple with the LastSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeen

`func (o *DnsEntryV22) SetLastSeen(v string)`

SetLastSeen sets LastSeen field to given value.

### HasLastSeen

`func (o *DnsEntryV22) HasLastSeen() bool`

HasLastSeen returns a boolean if a field has been set.

### GetStatus

`func (o *DnsEntryV22) GetStatus() bool`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DnsEntryV22) GetStatusOk() (*bool, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DnsEntryV22) SetStatus(v bool)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *DnsEntryV22) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDomainRegistered

`func (o *DnsEntryV22) GetDomainRegistered() bool`

GetDomainRegistered returns the DomainRegistered field if non-nil, zero value otherwise.

### GetDomainRegisteredOk

`func (o *DnsEntryV22) GetDomainRegisteredOk() (*bool, bool)`

GetDomainRegisteredOk returns a tuple with the DomainRegistered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainRegistered

`func (o *DnsEntryV22) SetDomainRegistered(v bool)`

SetDomainRegistered sets DomainRegistered field to given value.

### HasDomainRegistered

`func (o *DnsEntryV22) HasDomainRegistered() bool`

HasDomainRegistered returns a boolean if a field has been set.

### GetDnsTypes

`func (o *DnsEntryV22) GetDnsTypes() map[string]interface{}`

GetDnsTypes returns the DnsTypes field if non-nil, zero value otherwise.

### GetDnsTypesOk

`func (o *DnsEntryV22) GetDnsTypesOk() (*map[string]interface{}, bool)`

GetDnsTypesOk returns a tuple with the DnsTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTypes

`func (o *DnsEntryV22) SetDnsTypes(v map[string]interface{})`

SetDnsTypes sets DnsTypes field to given value.

### HasDnsTypes

`func (o *DnsEntryV22) HasDnsTypes() bool`

HasDnsTypes returns a boolean if a field has been set.

### GetDnsRecords

`func (o *DnsEntryV22) GetDnsRecords() []DnsRecord`

GetDnsRecords returns the DnsRecords field if non-nil, zero value otherwise.

### GetDnsRecordsOk

`func (o *DnsEntryV22) GetDnsRecordsOk() (*[]DnsRecord, bool)`

GetDnsRecordsOk returns a tuple with the DnsRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsRecords

`func (o *DnsEntryV22) SetDnsRecords(v []DnsRecord)`

SetDnsRecords sets DnsRecords field to given value.

### HasDnsRecords

`func (o *DnsEntryV22) HasDnsRecords() bool`

HasDnsRecords returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


