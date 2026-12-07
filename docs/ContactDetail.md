# ContactDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | What the value is. | [optional] 
**Value** | Pointer to **string** | The email address in lowercase, or the phone or fax number in E.164 form. | [optional] 
**SourcePage** | Pointer to **string** | A page of the site the value was found on. | [optional] 
**FirstSeen** | Pointer to **string** | Date of the first crawl the value was seen in. | [optional] 
**LastSeen** | Pointer to **string** | Date of the latest crawl the value was seen in. An old date means the site may no longer show it. | [optional] 

## Methods

### NewContactDetail

`func NewContactDetail() *ContactDetail`

NewContactDetail instantiates a new ContactDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContactDetailWithDefaults

`func NewContactDetailWithDefaults() *ContactDetail`

NewContactDetailWithDefaults instantiates a new ContactDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ContactDetail) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ContactDetail) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ContactDetail) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ContactDetail) HasType() bool`

HasType returns a boolean if a field has been set.

### GetValue

`func (o *ContactDetail) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ContactDetail) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ContactDetail) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *ContactDetail) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetSourcePage

`func (o *ContactDetail) GetSourcePage() string`

GetSourcePage returns the SourcePage field if non-nil, zero value otherwise.

### GetSourcePageOk

`func (o *ContactDetail) GetSourcePageOk() (*string, bool)`

GetSourcePageOk returns a tuple with the SourcePage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePage

`func (o *ContactDetail) SetSourcePage(v string)`

SetSourcePage sets SourcePage field to given value.

### HasSourcePage

`func (o *ContactDetail) HasSourcePage() bool`

HasSourcePage returns a boolean if a field has been set.

### GetFirstSeen

`func (o *ContactDetail) GetFirstSeen() string`

GetFirstSeen returns the FirstSeen field if non-nil, zero value otherwise.

### GetFirstSeenOk

`func (o *ContactDetail) GetFirstSeenOk() (*string, bool)`

GetFirstSeenOk returns a tuple with the FirstSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeen

`func (o *ContactDetail) SetFirstSeen(v string)`

SetFirstSeen sets FirstSeen field to given value.

### HasFirstSeen

`func (o *ContactDetail) HasFirstSeen() bool`

HasFirstSeen returns a boolean if a field has been set.

### GetLastSeen

`func (o *ContactDetail) GetLastSeen() string`

GetLastSeen returns the LastSeen field if non-nil, zero value otherwise.

### GetLastSeenOk

`func (o *ContactDetail) GetLastSeenOk() (*string, bool)`

GetLastSeenOk returns a tuple with the LastSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeen

`func (o *ContactDetail) SetLastSeen(v string)`

SetLastSeen sets LastSeen field to given value.

### HasLastSeen

`func (o *ContactDetail) HasLastSeen() bool`

HasLastSeen returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


