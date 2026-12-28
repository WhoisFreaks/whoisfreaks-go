# DnsRecordV24

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **int32** | Numeric DNS record type: 1 A, 2 NS, 5 CNAME, 6 SOA, 12 PTR, 15 MX, 16 TXT, 28 AAAA, 99 SPF. | [optional] 
**DnsType** | Pointer to **string** | Record type name, e.g. A, MX, TXT | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Ttl** | Pointer to **int32** |  | [optional] 
**RawText** | Pointer to **string** | The record in zone-file format | [optional] 
**RRsetType** | Pointer to **int32** |  | [optional] 
**FirstSeen** | Pointer to **NullableString** | Date this record was first observed (yyyy-MM-dd). null for a few old records whose first day is not known | [optional] 
**LastSeen** | Pointer to **string** | Date this record was last observed (yyyy-MM-dd) | [optional] 
**SingleName** | Pointer to **string** | Target host for NS, CNAME and PTR records | [optional] 
**Address** | Pointer to **string** |  | [optional] 
**Priority** | Pointer to **int32** |  | [optional] 
**Exchange** | Pointer to **string** |  | [optional] 
**Target** | Pointer to **string** |  | [optional] 
**Strings** | Pointer to **[]string** |  | [optional] 
**Host** | Pointer to **string** |  | [optional] 
**Admin** | Pointer to **string** |  | [optional] 
**Serial** | Pointer to **int64** | SOA serial; values above 2^31 are common, so it is 64-bit | [optional] 
**Refresh** | Pointer to **int32** |  | [optional] 
**Retry** | Pointer to **int32** |  | [optional] 
**Expire** | Pointer to **int32** |  | [optional] 
**Minimum** | Pointer to **int32** |  | [optional] 

## Methods

### NewDnsRecordV24

`func NewDnsRecordV24() *DnsRecordV24`

NewDnsRecordV24 instantiates a new DnsRecordV24 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDnsRecordV24WithDefaults

`func NewDnsRecordV24WithDefaults() *DnsRecordV24`

NewDnsRecordV24WithDefaults instantiates a new DnsRecordV24 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *DnsRecordV24) GetType() int32`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *DnsRecordV24) GetTypeOk() (*int32, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *DnsRecordV24) SetType(v int32)`

SetType sets Type field to given value.

### HasType

`func (o *DnsRecordV24) HasType() bool`

HasType returns a boolean if a field has been set.

### GetDnsType

`func (o *DnsRecordV24) GetDnsType() string`

GetDnsType returns the DnsType field if non-nil, zero value otherwise.

### GetDnsTypeOk

`func (o *DnsRecordV24) GetDnsTypeOk() (*string, bool)`

GetDnsTypeOk returns a tuple with the DnsType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsType

`func (o *DnsRecordV24) SetDnsType(v string)`

SetDnsType sets DnsType field to given value.

### HasDnsType

`func (o *DnsRecordV24) HasDnsType() bool`

HasDnsType returns a boolean if a field has been set.

### GetName

`func (o *DnsRecordV24) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DnsRecordV24) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DnsRecordV24) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *DnsRecordV24) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTtl

`func (o *DnsRecordV24) GetTtl() int32`

GetTtl returns the Ttl field if non-nil, zero value otherwise.

### GetTtlOk

`func (o *DnsRecordV24) GetTtlOk() (*int32, bool)`

GetTtlOk returns a tuple with the Ttl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTtl

`func (o *DnsRecordV24) SetTtl(v int32)`

SetTtl sets Ttl field to given value.

### HasTtl

`func (o *DnsRecordV24) HasTtl() bool`

HasTtl returns a boolean if a field has been set.

### GetRawText

`func (o *DnsRecordV24) GetRawText() string`

GetRawText returns the RawText field if non-nil, zero value otherwise.

### GetRawTextOk

`func (o *DnsRecordV24) GetRawTextOk() (*string, bool)`

GetRawTextOk returns a tuple with the RawText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRawText

`func (o *DnsRecordV24) SetRawText(v string)`

SetRawText sets RawText field to given value.

### HasRawText

`func (o *DnsRecordV24) HasRawText() bool`

HasRawText returns a boolean if a field has been set.

### GetRRsetType

`func (o *DnsRecordV24) GetRRsetType() int32`

GetRRsetType returns the RRsetType field if non-nil, zero value otherwise.

### GetRRsetTypeOk

`func (o *DnsRecordV24) GetRRsetTypeOk() (*int32, bool)`

GetRRsetTypeOk returns a tuple with the RRsetType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRRsetType

`func (o *DnsRecordV24) SetRRsetType(v int32)`

SetRRsetType sets RRsetType field to given value.

### HasRRsetType

`func (o *DnsRecordV24) HasRRsetType() bool`

HasRRsetType returns a boolean if a field has been set.

### GetFirstSeen

`func (o *DnsRecordV24) GetFirstSeen() string`

GetFirstSeen returns the FirstSeen field if non-nil, zero value otherwise.

### GetFirstSeenOk

`func (o *DnsRecordV24) GetFirstSeenOk() (*string, bool)`

GetFirstSeenOk returns a tuple with the FirstSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeen

`func (o *DnsRecordV24) SetFirstSeen(v string)`

SetFirstSeen sets FirstSeen field to given value.

### HasFirstSeen

`func (o *DnsRecordV24) HasFirstSeen() bool`

HasFirstSeen returns a boolean if a field has been set.

### SetFirstSeenNil

`func (o *DnsRecordV24) SetFirstSeenNil(b bool)`

 SetFirstSeenNil sets the value for FirstSeen to be an explicit nil

### UnsetFirstSeen
`func (o *DnsRecordV24) UnsetFirstSeen()`

UnsetFirstSeen ensures that no value is present for FirstSeen, not even an explicit nil
### GetLastSeen

`func (o *DnsRecordV24) GetLastSeen() string`

GetLastSeen returns the LastSeen field if non-nil, zero value otherwise.

### GetLastSeenOk

`func (o *DnsRecordV24) GetLastSeenOk() (*string, bool)`

GetLastSeenOk returns a tuple with the LastSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeen

`func (o *DnsRecordV24) SetLastSeen(v string)`

SetLastSeen sets LastSeen field to given value.

### HasLastSeen

`func (o *DnsRecordV24) HasLastSeen() bool`

HasLastSeen returns a boolean if a field has been set.

### GetSingleName

`func (o *DnsRecordV24) GetSingleName() string`

GetSingleName returns the SingleName field if non-nil, zero value otherwise.

### GetSingleNameOk

`func (o *DnsRecordV24) GetSingleNameOk() (*string, bool)`

GetSingleNameOk returns a tuple with the SingleName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSingleName

`func (o *DnsRecordV24) SetSingleName(v string)`

SetSingleName sets SingleName field to given value.

### HasSingleName

`func (o *DnsRecordV24) HasSingleName() bool`

HasSingleName returns a boolean if a field has been set.

### GetAddress

`func (o *DnsRecordV24) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *DnsRecordV24) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *DnsRecordV24) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *DnsRecordV24) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### GetPriority

`func (o *DnsRecordV24) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *DnsRecordV24) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *DnsRecordV24) SetPriority(v int32)`

SetPriority sets Priority field to given value.

### HasPriority

`func (o *DnsRecordV24) HasPriority() bool`

HasPriority returns a boolean if a field has been set.

### GetExchange

`func (o *DnsRecordV24) GetExchange() string`

GetExchange returns the Exchange field if non-nil, zero value otherwise.

### GetExchangeOk

`func (o *DnsRecordV24) GetExchangeOk() (*string, bool)`

GetExchangeOk returns a tuple with the Exchange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExchange

`func (o *DnsRecordV24) SetExchange(v string)`

SetExchange sets Exchange field to given value.

### HasExchange

`func (o *DnsRecordV24) HasExchange() bool`

HasExchange returns a boolean if a field has been set.

### GetTarget

`func (o *DnsRecordV24) GetTarget() string`

GetTarget returns the Target field if non-nil, zero value otherwise.

### GetTargetOk

`func (o *DnsRecordV24) GetTargetOk() (*string, bool)`

GetTargetOk returns a tuple with the Target field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTarget

`func (o *DnsRecordV24) SetTarget(v string)`

SetTarget sets Target field to given value.

### HasTarget

`func (o *DnsRecordV24) HasTarget() bool`

HasTarget returns a boolean if a field has been set.

### GetStrings

`func (o *DnsRecordV24) GetStrings() []string`

GetStrings returns the Strings field if non-nil, zero value otherwise.

### GetStringsOk

`func (o *DnsRecordV24) GetStringsOk() (*[]string, bool)`

GetStringsOk returns a tuple with the Strings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStrings

`func (o *DnsRecordV24) SetStrings(v []string)`

SetStrings sets Strings field to given value.

### HasStrings

`func (o *DnsRecordV24) HasStrings() bool`

HasStrings returns a boolean if a field has been set.

### GetHost

`func (o *DnsRecordV24) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *DnsRecordV24) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *DnsRecordV24) SetHost(v string)`

SetHost sets Host field to given value.

### HasHost

`func (o *DnsRecordV24) HasHost() bool`

HasHost returns a boolean if a field has been set.

### GetAdmin

`func (o *DnsRecordV24) GetAdmin() string`

GetAdmin returns the Admin field if non-nil, zero value otherwise.

### GetAdminOk

`func (o *DnsRecordV24) GetAdminOk() (*string, bool)`

GetAdminOk returns a tuple with the Admin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmin

`func (o *DnsRecordV24) SetAdmin(v string)`

SetAdmin sets Admin field to given value.

### HasAdmin

`func (o *DnsRecordV24) HasAdmin() bool`

HasAdmin returns a boolean if a field has been set.

### GetSerial

`func (o *DnsRecordV24) GetSerial() int64`

GetSerial returns the Serial field if non-nil, zero value otherwise.

### GetSerialOk

`func (o *DnsRecordV24) GetSerialOk() (*int64, bool)`

GetSerialOk returns a tuple with the Serial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerial

`func (o *DnsRecordV24) SetSerial(v int64)`

SetSerial sets Serial field to given value.

### HasSerial

`func (o *DnsRecordV24) HasSerial() bool`

HasSerial returns a boolean if a field has been set.

### GetRefresh

`func (o *DnsRecordV24) GetRefresh() int32`

GetRefresh returns the Refresh field if non-nil, zero value otherwise.

### GetRefreshOk

`func (o *DnsRecordV24) GetRefreshOk() (*int32, bool)`

GetRefreshOk returns a tuple with the Refresh field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefresh

`func (o *DnsRecordV24) SetRefresh(v int32)`

SetRefresh sets Refresh field to given value.

### HasRefresh

`func (o *DnsRecordV24) HasRefresh() bool`

HasRefresh returns a boolean if a field has been set.

### GetRetry

`func (o *DnsRecordV24) GetRetry() int32`

GetRetry returns the Retry field if non-nil, zero value otherwise.

### GetRetryOk

`func (o *DnsRecordV24) GetRetryOk() (*int32, bool)`

GetRetryOk returns a tuple with the Retry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetry

`func (o *DnsRecordV24) SetRetry(v int32)`

SetRetry sets Retry field to given value.

### HasRetry

`func (o *DnsRecordV24) HasRetry() bool`

HasRetry returns a boolean if a field has been set.

### GetExpire

`func (o *DnsRecordV24) GetExpire() int32`

GetExpire returns the Expire field if non-nil, zero value otherwise.

### GetExpireOk

`func (o *DnsRecordV24) GetExpireOk() (*int32, bool)`

GetExpireOk returns a tuple with the Expire field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpire

`func (o *DnsRecordV24) SetExpire(v int32)`

SetExpire sets Expire field to given value.

### HasExpire

`func (o *DnsRecordV24) HasExpire() bool`

HasExpire returns a boolean if a field has been set.

### GetMinimum

`func (o *DnsRecordV24) GetMinimum() int32`

GetMinimum returns the Minimum field if non-nil, zero value otherwise.

### GetMinimumOk

`func (o *DnsRecordV24) GetMinimumOk() (*int32, bool)`

GetMinimumOk returns a tuple with the Minimum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimum

`func (o *DnsRecordV24) SetMinimum(v int32)`

SetMinimum sets Minimum field to given value.

### HasMinimum

`func (o *DnsRecordV24) HasMinimum() bool`

HasMinimum returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


