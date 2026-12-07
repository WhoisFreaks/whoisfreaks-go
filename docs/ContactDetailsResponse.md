# ContactDetailsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | Pointer to **string** | The hostname that was looked up, lowercased, with a leading www. removed and an internationalized name in its xn-- form. | [optional] 
**Page** | Pointer to **int32** | The page returned, starting at 1. | [optional] 
**TotalPages** | Pointer to **int32** | Number of pages for the contacts you asked for (all types, or only the type you passed), at up to 100 contacts per page. | [optional] 
**TotalEmails** | Pointer to **int32** | Number of emails the site has. Left out when type is phone or fax. | [optional] 
**TotalPhones** | Pointer to **int32** | Number of phone numbers the site has. Left out when type is email or fax. | [optional] 
**TotalFaxes** | Pointer to **int32** | Number of fax numbers the site has. Left out when type is email or phone. | [optional] 
**Contacts** | Pointer to [**[]ContactDetail**](ContactDetail.md) | The site&#39;s contacts on this page. Without type, all three types are mixed in a fixed order, so paging never repeats or skips a contact. With type, they are ranked best first. | [optional] 

## Methods

### NewContactDetailsResponse

`func NewContactDetailsResponse() *ContactDetailsResponse`

NewContactDetailsResponse instantiates a new ContactDetailsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContactDetailsResponseWithDefaults

`func NewContactDetailsResponseWithDefaults() *ContactDetailsResponse`

NewContactDetailsResponseWithDefaults instantiates a new ContactDetailsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomainName

`func (o *ContactDetailsResponse) GetDomainName() string`

GetDomainName returns the DomainName field if non-nil, zero value otherwise.

### GetDomainNameOk

`func (o *ContactDetailsResponse) GetDomainNameOk() (*string, bool)`

GetDomainNameOk returns a tuple with the DomainName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainName

`func (o *ContactDetailsResponse) SetDomainName(v string)`

SetDomainName sets DomainName field to given value.

### HasDomainName

`func (o *ContactDetailsResponse) HasDomainName() bool`

HasDomainName returns a boolean if a field has been set.

### GetPage

`func (o *ContactDetailsResponse) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *ContactDetailsResponse) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *ContactDetailsResponse) SetPage(v int32)`

SetPage sets Page field to given value.

### HasPage

`func (o *ContactDetailsResponse) HasPage() bool`

HasPage returns a boolean if a field has been set.

### GetTotalPages

`func (o *ContactDetailsResponse) GetTotalPages() int32`

GetTotalPages returns the TotalPages field if non-nil, zero value otherwise.

### GetTotalPagesOk

`func (o *ContactDetailsResponse) GetTotalPagesOk() (*int32, bool)`

GetTotalPagesOk returns a tuple with the TotalPages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPages

`func (o *ContactDetailsResponse) SetTotalPages(v int32)`

SetTotalPages sets TotalPages field to given value.

### HasTotalPages

`func (o *ContactDetailsResponse) HasTotalPages() bool`

HasTotalPages returns a boolean if a field has been set.

### GetTotalEmails

`func (o *ContactDetailsResponse) GetTotalEmails() int32`

GetTotalEmails returns the TotalEmails field if non-nil, zero value otherwise.

### GetTotalEmailsOk

`func (o *ContactDetailsResponse) GetTotalEmailsOk() (*int32, bool)`

GetTotalEmailsOk returns a tuple with the TotalEmails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalEmails

`func (o *ContactDetailsResponse) SetTotalEmails(v int32)`

SetTotalEmails sets TotalEmails field to given value.

### HasTotalEmails

`func (o *ContactDetailsResponse) HasTotalEmails() bool`

HasTotalEmails returns a boolean if a field has been set.

### GetTotalPhones

`func (o *ContactDetailsResponse) GetTotalPhones() int32`

GetTotalPhones returns the TotalPhones field if non-nil, zero value otherwise.

### GetTotalPhonesOk

`func (o *ContactDetailsResponse) GetTotalPhonesOk() (*int32, bool)`

GetTotalPhonesOk returns a tuple with the TotalPhones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalPhones

`func (o *ContactDetailsResponse) SetTotalPhones(v int32)`

SetTotalPhones sets TotalPhones field to given value.

### HasTotalPhones

`func (o *ContactDetailsResponse) HasTotalPhones() bool`

HasTotalPhones returns a boolean if a field has been set.

### GetTotalFaxes

`func (o *ContactDetailsResponse) GetTotalFaxes() int32`

GetTotalFaxes returns the TotalFaxes field if non-nil, zero value otherwise.

### GetTotalFaxesOk

`func (o *ContactDetailsResponse) GetTotalFaxesOk() (*int32, bool)`

GetTotalFaxesOk returns a tuple with the TotalFaxes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalFaxes

`func (o *ContactDetailsResponse) SetTotalFaxes(v int32)`

SetTotalFaxes sets TotalFaxes field to given value.

### HasTotalFaxes

`func (o *ContactDetailsResponse) HasTotalFaxes() bool`

HasTotalFaxes returns a boolean if a field has been set.

### GetContacts

`func (o *ContactDetailsResponse) GetContacts() []ContactDetail`

GetContacts returns the Contacts field if non-nil, zero value otherwise.

### GetContactsOk

`func (o *ContactDetailsResponse) GetContactsOk() (*[]ContactDetail, bool)`

GetContactsOk returns a tuple with the Contacts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContacts

`func (o *ContactDetailsResponse) SetContacts(v []ContactDetail)`

SetContacts sets Contacts field to given value.

### HasContacts

`func (o *ContactDetailsResponse) HasContacts() bool`

HasContacts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


