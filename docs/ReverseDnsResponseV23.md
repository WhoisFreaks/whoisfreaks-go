# ReverseDnsResponseV23

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalRecords** | Pointer to **int32** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. | [optional] 
**TotalRecordsCapped** | Pointer to **bool** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 only. | [optional] 
**TotalPages** | Pointer to **int32** |  | [optional] 
**CurrentPage** | Pointer to **int32** |  | [optional] 
**ReverseDnsRecords** | Pointer to [**[]DnsEntryV22**](DnsEntryV22.md) |  | [optional] 

## Methods

### NewReverseDnsResponseV23

`func NewReverseDnsResponseV23() *ReverseDnsResponseV23`

NewReverseDnsResponseV23 instantiates a new ReverseDnsResponseV23 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReverseDnsResponseV23WithDefaults

`func NewReverseDnsResponseV23WithDefaults() *ReverseDnsResponseV23`

NewReverseDnsResponseV23WithDefaults instantiates a new ReverseDnsResponseV23 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotalRecords

`func (o *ReverseDnsResponseV23) GetTotalRecords() int32`

GetTotalRecords returns the TotalRecords field if non-nil, zero value otherwise.

### GetTotalRecordsOk

`func (o *ReverseDnsResponseV23) GetTotalRecordsOk() (*int32, bool)`

GetTotalRecordsOk returns a tuple with the TotalRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalRecords

`func (o *ReverseDnsResponseV23) SetTotalRecords(v int32)`

SetTotalRecords sets TotalRecords field to given value.

### HasTotalRecords

`func (o *ReverseDnsResponseV23) HasTotalRecords() bool`

HasTotalRecords returns a boolean if a field has been set.

### GetTotalRecordsCapped

`func (o *ReverseDnsResponseV23) GetTotalRecordsCapped() bool`

GetTotalRecordsCapped returns the TotalRecordsCapped field if non-nil, zero value otherwise.

### GetTotalRecordsCappedOk

`func (o *ReverseDnsResponseV23) GetTotalRecordsCappedOk() (*bool, bool)`

GetTotalRecordsCappedOk returns a tuple with the TotalRecordsCapped field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalRecordsCapped

`func (o *ReverseDnsResponseV23) SetTotalRecordsCapped(v bool)`

SetTotalRecordsCapped sets TotalRecordsCapped field to given value.

### HasTotalRecordsCapped

`func (o *ReverseDnsResponseV23) HasTotalRecordsCapped() bool`

HasTotalRecordsCapped returns a boolean if a field has been set.

### GetTotalPages

`func (o *ReverseDnsResponseV23) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *ReverseDnsResponseV23) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *ReverseDnsResponseV23) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.

### HasTotalPages

`func (o *ReverseDnsResponseV23) HasTotalPages() bool`

HasTotalPages returns a boolean if a field has been set.

### GetCurrentPage

`func (o *ReverseDnsResponseV23) GetCurrentPage() int32`

GetCurrentPage returns the CurrentPage field if non-nil, zero value otherwise.

### GetCurrentPageOk

`func (o *ReverseDnsResponseV23) GetCurrentPageOk() (*int32, bool)`

GetCurrentPageOk returns a tuple with the CurrentPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPage

`func (o *ReverseDnsResponseV23) SetCurrentPage(v int32)`

SetCurrentPage sets CurrentPage field to given value.

### HasCurrentPage

`func (o *ReverseDnsResponseV23) HasCurrentPage() bool`

HasCurrentPage returns a boolean if a field has been set.

### GetReverseDnsRecords

`func (o *ReverseDnsResponseV23) GetReverseDnsRecords() []DnsEntryV22`

GetReverseDnsRecords returns the ReverseDnsRecords field if non-nil, zero value otherwise.

### GetReverseDnsRecordsOk

`func (o *ReverseDnsResponseV23) GetReverseDnsRecordsOk() (*[]DnsEntryV22, bool)`

GetReverseDnsRecordsOk returns a tuple with the ReverseDnsRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReverseDnsRecords

`func (o *ReverseDnsResponseV23) SetReverseDnsRecords(v []DnsEntryV22)`

SetReverseDnsRecords sets ReverseDnsRecords field to given value.

### HasReverseDnsRecords

`func (o *ReverseDnsResponseV23) HasReverseDnsRecords() bool`

HasReverseDnsRecords returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


