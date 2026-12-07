# ReverseWhoisV3Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | Pointer to **bool** |  | [optional] 
**TotalRecords** | Pointer to **int64** | Approximate number of distinct matching domains | [optional] 
**CurrentPage** | Pointer to **int64** |  | [optional] 
**TotalPages** | Pointer to **int64** |  | [optional] 
**HasNextPage** | Pointer to **bool** | True when nextPageToken is set. The page after the last full page can come back empty. | [optional] 
**NextPageToken** | Pointer to **string** | Pass as pageToken to get the next page | [optional] 
**Data** | Pointer to [**[]WhoisRecordV3**](WhoisRecordV3.md) |  | [optional] 

## Methods

### NewReverseWhoisV3Response

`func NewReverseWhoisV3Response() *ReverseWhoisV3Response`

NewReverseWhoisV3Response instantiates a new ReverseWhoisV3Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReverseWhoisV3ResponseWithDefaults

`func NewReverseWhoisV3ResponseWithDefaults() *ReverseWhoisV3Response`

NewReverseWhoisV3ResponseWithDefaults instantiates a new ReverseWhoisV3Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *ReverseWhoisV3Response) GetStatus() bool`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ReverseWhoisV3Response) GetStatusOk() (*bool, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ReverseWhoisV3Response) SetStatus(v bool)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ReverseWhoisV3Response) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetTotalRecords

`func (o *ReverseWhoisV3Response) GetTotalRecords() int64`

GetTotalRecords returns the TotalRecords field if non-nil, zero value otherwise.

### GetTotalRecordsOk

`func (o *ReverseWhoisV3Response) GetTotalRecordsOk() (*int64, bool)`

GetTotalRecordsOk returns a tuple with the TotalRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalRecords

`func (o *ReverseWhoisV3Response) SetTotalRecords(v int64)`

SetTotalRecords sets TotalRecords field to given value.

### HasTotalRecords

`func (o *ReverseWhoisV3Response) HasTotalRecords() bool`

HasTotalRecords returns a boolean if a field has been set.

### GetCurrentPage

`func (o *ReverseWhoisV3Response) GetCurrentPage() int64`

GetCurrentPage returns the CurrentPage field if non-nil, zero value otherwise.

### GetCurrentPageOk

`func (o *ReverseWhoisV3Response) GetCurrentPageOk() (*int64, bool)`

GetCurrentPageOk returns a tuple with the CurrentPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPage

`func (o *ReverseWhoisV3Response) SetCurrentPage(v int64)`

SetCurrentPage sets CurrentPage field to given value.

### HasCurrentPage

`func (o *ReverseWhoisV3Response) HasCurrentPage() bool`

HasCurrentPage returns a boolean if a field has been set.

### GetTotalPages

`func (o *ReverseWhoisV3Response) GetTotalPages() int64`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *ReverseWhoisV3Response) GetTotalPagesOk() (*int64, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *ReverseWhoisV3Response) SetTotalPages(v int64)`

SetTotalPages sets TotalPages field to given value.

### HasTotalPages

`func (o *ReverseWhoisV3Response) HasTotalPages() bool`

HasTotalPages returns a boolean if a field has been set.

### GetHasNextPage

`func (o *ReverseWhoisV3Response) GetHasNextPage() bool`

GetHasNextPage returns the HasNextPage field if non-nil, zero value otherwise.

### GetHasNextPageOk

`func (o *ReverseWhoisV3Response) GetHasNextPageOk() (*bool, bool)`

GetHasNextPageOk returns a tuple with the HasNextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasNextPage

`func (o *ReverseWhoisV3Response) SetHasNextPage(v bool)`

SetHasNextPage sets HasNextPage field to given value.

### HasHasNextPage

`func (o *ReverseWhoisV3Response) HasHasNextPage() bool`

HasHasNextPage returns a boolean if a field has been set.

### GetNextPageToken

`func (o *ReverseWhoisV3Response) GetNextPageToken() string`

GetNextPageToken returns the NextPageToken field if non-nil, zero value otherwise.

### GetNextPageTokenOk

`func (o *ReverseWhoisV3Response) GetNextPageTokenOk() (*string, bool)`

GetNextPageTokenOk returns a tuple with the NextPageToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPageToken

`func (o *ReverseWhoisV3Response) SetNextPageToken(v string)`

SetNextPageToken sets NextPageToken field to given value.

### HasNextPageToken

`func (o *ReverseWhoisV3Response) HasNextPageToken() bool`

HasNextPageToken returns a boolean if a field has been set.

### GetData

`func (o *ReverseWhoisV3Response) GetData() []WhoisRecordV3`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ReverseWhoisV3Response) GetDataOk() (*[]WhoisRecordV3, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ReverseWhoisV3Response) SetData(v []WhoisRecordV3)`

SetData sets Data field to given value.

### HasData

`func (o *ReverseWhoisV3Response) HasData() bool`

HasData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


