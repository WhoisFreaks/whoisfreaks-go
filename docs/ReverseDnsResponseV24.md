# ReverseDnsResponseV24

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalRecords** | Pointer to **int32** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. | [optional] 
**TotalRecordsCapped** | Pointer to **bool** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 onwards. | [optional] 
**TotalPages** | Pointer to **int32** |  | [optional] 
**CurrentPage** | Pointer to **int32** |  | [optional] 
**ReverseDnsRecords** | Pointer to [**[]DnsEntryV24**](DnsEntryV24.md) |  | [optional] 

## Methods

### NewReverseDnsResponseV24

`func NewReverseDnsResponseV24() *ReverseDnsResponseV24`

NewReverseDnsResponseV24 instantiates a new ReverseDnsResponseV24 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReverseDnsResponseV24WithDefaults

`func NewReverseDnsResponseV24WithDefaults() *ReverseDnsResponseV24`

NewReverseDnsResponseV24WithDefaults instantiates a new ReverseDnsResponseV24 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotalRecords

`func (o *ReverseDnsResponseV24) GetTotalRecords() int32`

GetTotalRecords returns the TotalRecords field if non-nil, zero value otherwise.

### GetTotalRecordsOk

`func (o *ReverseDnsResponseV24) GetTotalRecordsOk() (*int32, bool)`

GetTotalRecordsOk returns a tuple with the TotalRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalRecords

`func (o *ReverseDnsResponseV24) SetTotalRecords(v int32)`

SetTotalRecords sets TotalRecords field to given value.

### HasTotalRecords

`func (o *ReverseDnsResponseV24) HasTotalRecords() bool`

HasTotalRecords returns a boolean if a field has been set.

### GetTotalRecordsCapped

`func (o *ReverseDnsResponseV24) GetTotalRecordsCapped() bool`

GetTotalRecordsCapped returns the TotalRecordsCapped field if non-nil, zero value otherwise.

### GetTotalRecordsCappedOk

`func (o *ReverseDnsResponseV24) GetTotalRecordsCappedOk() (*bool, bool)`

GetTotalRecordsCappedOk returns a tuple with the TotalRecordsCapped field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalRecordsCapped

`func (o *ReverseDnsResponseV24) SetTotalRecordsCapped(v bool)`

SetTotalRecordsCapped sets TotalRecordsCapped field to given value.

### HasTotalRecordsCapped

`func (o *ReverseDnsResponseV24) HasTotalRecordsCapped() bool`

HasTotalRecordsCapped returns a boolean if a field has been set.

### GetTotalPages

`func (o *ReverseDnsResponseV24) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *ReverseDnsResponseV24) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *ReverseDnsResponseV24) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.

### HasTotalPages

`func (o *ReverseDnsResponseV24) HasTotalPages() bool`

HasTotalPages returns a boolean if a field has been set.

### GetCurrentPage

`func (o *ReverseDnsResponseV24) GetCurrentPage() int32`

GetCurrentPage returns the CurrentPage field if non-nil, zero value otherwise.

### GetCurrentPageOk

`func (o *ReverseDnsResponseV24) GetCurrentPageOk() (*int32, bool)`

GetCurrentPageOk returns a tuple with the CurrentPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPage

`func (o *ReverseDnsResponseV24) SetCurrentPage(v int32)`

SetCurrentPage sets CurrentPage field to given value.

### HasCurrentPage

`func (o *ReverseDnsResponseV24) HasCurrentPage() bool`

HasCurrentPage returns a boolean if a field has been set.

### GetReverseDnsRecords

`func (o *ReverseDnsResponseV24) GetReverseDnsRecords() []DnsEntryV24`

GetReverseDnsRecords returns the ReverseDnsRecords field if non-nil, zero value otherwise.

### GetReverseDnsRecordsOk

`func (o *ReverseDnsResponseV24) GetReverseDnsRecordsOk() (*[]DnsEntryV24, bool)`

GetReverseDnsRecordsOk returns a tuple with the ReverseDnsRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReverseDnsRecords

`func (o *ReverseDnsResponseV24) SetReverseDnsRecords(v []DnsEntryV24)`

SetReverseDnsRecords sets ReverseDnsRecords field to given value.

### HasReverseDnsRecords

`func (o *ReverseDnsResponseV24) HasReverseDnsRecords() bool`

HasReverseDnsRecords returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


