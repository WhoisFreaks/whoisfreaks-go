# HistoricalDnsResponseV22

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalRecords** | Pointer to **int32** |  | [optional] 
**TotalPages** | Pointer to **int32** |  | [optional] 
**CurrentPage** | Pointer to **int32** |  | [optional] 
**HistoricalDnsRecords** | Pointer to [**[]DnsEntryV22**](DnsEntryV22.md) |  | [optional] 

## Methods

### NewHistoricalDnsResponseV22

`func NewHistoricalDnsResponseV22() *HistoricalDnsResponseV22`

NewHistoricalDnsResponseV22 instantiates a new HistoricalDnsResponseV22 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHistoricalDnsResponseV22WithDefaults

`func NewHistoricalDnsResponseV22WithDefaults() *HistoricalDnsResponseV22`

NewHistoricalDnsResponseV22WithDefaults instantiates a new HistoricalDnsResponseV22 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotalRecords

`func (o *HistoricalDnsResponseV22) GetTotalRecords() int32`

GetTotalRecords returns the TotalRecords field if non-nil, zero value otherwise.

### GetTotalRecordsOk

`func (o *HistoricalDnsResponseV22) GetTotalRecordsOk() (*int32, bool)`

GetTotalRecordsOk returns a tuple with the TotalRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalRecords

`func (o *HistoricalDnsResponseV22) SetTotalRecords(v int32)`

SetTotalRecords sets TotalRecords field to given value.

### HasTotalRecords

`func (o *HistoricalDnsResponseV22) HasTotalRecords() bool`

HasTotalRecords returns a boolean if a field has been set.

### GetTotalPages

`func (o *HistoricalDnsResponseV22) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *HistoricalDnsResponseV22) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *HistoricalDnsResponseV22) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.

### HasTotalPages

`func (o *HistoricalDnsResponseV22) HasTotalPages() bool`

HasTotalPages returns a boolean if a field has been set.

### GetCurrentPage

`func (o *HistoricalDnsResponseV22) GetCurrentPage() int32`

GetCurrentPage returns the CurrentPage field if non-nil, zero value otherwise.

### GetCurrentPageOk

`func (o *HistoricalDnsResponseV22) GetCurrentPageOk() (*int32, bool)`

GetCurrentPageOk returns a tuple with the CurrentPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPage

`func (o *HistoricalDnsResponseV22) SetCurrentPage(v int32)`

SetCurrentPage sets CurrentPage field to given value.

### HasCurrentPage

`func (o *HistoricalDnsResponseV22) HasCurrentPage() bool`

HasCurrentPage returns a boolean if a field has been set.

### GetHistoricalDnsRecords

`func (o *HistoricalDnsResponseV22) GetHistoricalDnsRecords() []DnsEntryV22`

GetHistoricalDnsRecords returns the HistoricalDnsRecords field if non-nil, zero value otherwise.

### GetHistoricalDnsRecordsOk

`func (o *HistoricalDnsResponseV22) GetHistoricalDnsRecordsOk() (*[]DnsEntryV22, bool)`

GetHistoricalDnsRecordsOk returns a tuple with the HistoricalDnsRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHistoricalDnsRecords

`func (o *HistoricalDnsResponseV22) SetHistoricalDnsRecords(v []DnsEntryV22)`

SetHistoricalDnsRecords sets HistoricalDnsRecords field to given value.

### HasHistoricalDnsRecords

`func (o *HistoricalDnsResponseV22) HasHistoricalDnsRecords() bool`

HasHistoricalDnsRecords returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


