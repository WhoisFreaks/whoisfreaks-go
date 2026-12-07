# RegistrarInformationV3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** |  | [optional] 
**IdType** | Pointer to **string** |  | [optional] 
**IanaId** | Pointer to **string** |  | [optional] 
**RegistryId** | Pointer to **string** |  | [optional] 
**Handle** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**RegistrarName** | Pointer to **string** |  | [optional] 
**NormalizedName** | Pointer to **string** |  | [optional] 
**WhoisServer** | Pointer to **string** |  | [optional] 
**RdapServer** | Pointer to **string** |  | [optional] 
**WebsiteUrl** | Pointer to **string** |  | [optional] 
**EmailAddress** | Pointer to **string** |  | [optional] 
**PhoneNumber** | Pointer to **string** |  | [optional] 
**AuthoritativeRegistryName** | Pointer to **string** |  | [optional] 
**OrganizationNumber** | Pointer to **string** |  | [optional] 
**IsSponsor** | Pointer to **bool** |  | [optional] 

## Methods

### NewRegistrarInformationV3

`func NewRegistrarInformationV3() *RegistrarInformationV3`

NewRegistrarInformationV3 instantiates a new RegistrarInformationV3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRegistrarInformationV3WithDefaults

`func NewRegistrarInformationV3WithDefaults() *RegistrarInformationV3`

NewRegistrarInformationV3WithDefaults instantiates a new RegistrarInformationV3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *RegistrarInformationV3) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *RegistrarInformationV3) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *RegistrarInformationV3) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *RegistrarInformationV3) HasId() bool`

HasId returns a boolean if a field has been set.

### GetIdType

`func (o *RegistrarInformationV3) GetIdType() string`

GetIdType returns the IdType field if non-nil, zero value otherwise.

### GetIdTypeOk

`func (o *RegistrarInformationV3) GetIdTypeOk() (*string, bool)`

GetIdTypeOk returns a tuple with the IdType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdType

`func (o *RegistrarInformationV3) SetIdType(v string)`

SetIdType sets IdType field to given value.

### HasIdType

`func (o *RegistrarInformationV3) HasIdType() bool`

HasIdType returns a boolean if a field has been set.

### GetIanaId

`func (o *RegistrarInformationV3) GetIanaId() string`

GetIanaId returns the IanaId field if non-nil, zero value otherwise.

### GetIanaIdOk

`func (o *RegistrarInformationV3) GetIanaIdOk() (*string, bool)`

GetIanaIdOk returns a tuple with the IanaId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIanaId

`func (o *RegistrarInformationV3) SetIanaId(v string)`

SetIanaId sets IanaId field to given value.

### HasIanaId

`func (o *RegistrarInformationV3) HasIanaId() bool`

HasIanaId returns a boolean if a field has been set.

### GetRegistryId

`func (o *RegistrarInformationV3) GetRegistryId() string`

GetRegistryId returns the RegistryId field if non-nil, zero value otherwise.

### GetRegistryIdOk

`func (o *RegistrarInformationV3) GetRegistryIdOk() (*string, bool)`

GetRegistryIdOk returns a tuple with the RegistryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistryId

`func (o *RegistrarInformationV3) SetRegistryId(v string)`

SetRegistryId sets RegistryId field to given value.

### HasRegistryId

`func (o *RegistrarInformationV3) HasRegistryId() bool`

HasRegistryId returns a boolean if a field has been set.

### GetHandle

`func (o *RegistrarInformationV3) GetHandle() string`

GetHandle returns the Handle field if non-nil, zero value otherwise.

### GetHandleOk

`func (o *RegistrarInformationV3) GetHandleOk() (*string, bool)`

GetHandleOk returns a tuple with the Handle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHandle

`func (o *RegistrarInformationV3) SetHandle(v string)`

SetHandle sets Handle field to given value.

### HasHandle

`func (o *RegistrarInformationV3) HasHandle() bool`

HasHandle returns a boolean if a field has been set.

### GetStatus

`func (o *RegistrarInformationV3) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *RegistrarInformationV3) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *RegistrarInformationV3) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *RegistrarInformationV3) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetRegistrarName

`func (o *RegistrarInformationV3) GetRegistrarName() string`

GetRegistrarName returns the RegistrarName field if non-nil, zero value otherwise.

### GetRegistrarNameOk

`func (o *RegistrarInformationV3) GetRegistrarNameOk() (*string, bool)`

GetRegistrarNameOk returns a tuple with the RegistrarName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrarName

`func (o *RegistrarInformationV3) SetRegistrarName(v string)`

SetRegistrarName sets RegistrarName field to given value.

### HasRegistrarName

`func (o *RegistrarInformationV3) HasRegistrarName() bool`

HasRegistrarName returns a boolean if a field has been set.

### GetNormalizedName

`func (o *RegistrarInformationV3) GetNormalizedName() string`

GetNormalizedName returns the NormalizedName field if non-nil, zero value otherwise.

### GetNormalizedNameOk

`func (o *RegistrarInformationV3) GetNormalizedNameOk() (*string, bool)`

GetNormalizedNameOk returns a tuple with the NormalizedName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNormalizedName

`func (o *RegistrarInformationV3) SetNormalizedName(v string)`

SetNormalizedName sets NormalizedName field to given value.

### HasNormalizedName

`func (o *RegistrarInformationV3) HasNormalizedName() bool`

HasNormalizedName returns a boolean if a field has been set.

### GetWhoisServer

`func (o *RegistrarInformationV3) GetWhoisServer() string`

GetWhoisServer returns the WhoisServer field if non-nil, zero value otherwise.

### GetWhoisServerOk

`func (o *RegistrarInformationV3) GetWhoisServerOk() (*string, bool)`

GetWhoisServerOk returns a tuple with the WhoisServer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhoisServer

`func (o *RegistrarInformationV3) SetWhoisServer(v string)`

SetWhoisServer sets WhoisServer field to given value.

### HasWhoisServer

`func (o *RegistrarInformationV3) HasWhoisServer() bool`

HasWhoisServer returns a boolean if a field has been set.

### GetRdapServer

`func (o *RegistrarInformationV3) GetRdapServer() string`

GetRdapServer returns the RdapServer field if non-nil, zero value otherwise.

### GetRdapServerOk

`func (o *RegistrarInformationV3) GetRdapServerOk() (*string, bool)`

GetRdapServerOk returns a tuple with the RdapServer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRdapServer

`func (o *RegistrarInformationV3) SetRdapServer(v string)`

SetRdapServer sets RdapServer field to given value.

### HasRdapServer

`func (o *RegistrarInformationV3) HasRdapServer() bool`

HasRdapServer returns a boolean if a field has been set.

### GetWebsiteUrl

`func (o *RegistrarInformationV3) GetWebsiteUrl() string`

GetWebsiteUrl returns the WebsiteUrl field if non-nil, zero value otherwise.

### GetWebsiteUrlOk

`func (o *RegistrarInformationV3) GetWebsiteUrlOk() (*string, bool)`

GetWebsiteUrlOk returns a tuple with the WebsiteUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsiteUrl

`func (o *RegistrarInformationV3) SetWebsiteUrl(v string)`

SetWebsiteUrl sets WebsiteUrl field to given value.

### HasWebsiteUrl

`func (o *RegistrarInformationV3) HasWebsiteUrl() bool`

HasWebsiteUrl returns a boolean if a field has been set.

### GetEmailAddress

`func (o *RegistrarInformationV3) GetEmailAddress() string`

GetEmailAddress returns the EmailAddress field if non-nil, zero value otherwise.

### GetEmailAddressOk

`func (o *RegistrarInformationV3) GetEmailAddressOk() (*string, bool)`

GetEmailAddressOk returns a tuple with the EmailAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailAddress

`func (o *RegistrarInformationV3) SetEmailAddress(v string)`

SetEmailAddress sets EmailAddress field to given value.

### HasEmailAddress

`func (o *RegistrarInformationV3) HasEmailAddress() bool`

HasEmailAddress returns a boolean if a field has been set.

### GetPhoneNumber

`func (o *RegistrarInformationV3) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *RegistrarInformationV3) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *RegistrarInformationV3) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *RegistrarInformationV3) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### GetAuthoritativeRegistryName

`func (o *RegistrarInformationV3) GetAuthoritativeRegistryName() string`

GetAuthoritativeRegistryName returns the AuthoritativeRegistryName field if non-nil, zero value otherwise.

### GetAuthoritativeRegistryNameOk

`func (o *RegistrarInformationV3) GetAuthoritativeRegistryNameOk() (*string, bool)`

GetAuthoritativeRegistryNameOk returns a tuple with the AuthoritativeRegistryName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthoritativeRegistryName

`func (o *RegistrarInformationV3) SetAuthoritativeRegistryName(v string)`

SetAuthoritativeRegistryName sets AuthoritativeRegistryName field to given value.

### HasAuthoritativeRegistryName

`func (o *RegistrarInformationV3) HasAuthoritativeRegistryName() bool`

HasAuthoritativeRegistryName returns a boolean if a field has been set.

### GetOrganizationNumber

`func (o *RegistrarInformationV3) GetOrganizationNumber() string`

GetOrganizationNumber returns the OrganizationNumber field if non-nil, zero value otherwise.

### GetOrganizationNumberOk

`func (o *RegistrarInformationV3) GetOrganizationNumberOk() (*string, bool)`

GetOrganizationNumberOk returns a tuple with the OrganizationNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationNumber

`func (o *RegistrarInformationV3) SetOrganizationNumber(v string)`

SetOrganizationNumber sets OrganizationNumber field to given value.

### HasOrganizationNumber

`func (o *RegistrarInformationV3) HasOrganizationNumber() bool`

HasOrganizationNumber returns a boolean if a field has been set.

### GetIsSponsor

`func (o *RegistrarInformationV3) GetIsSponsor() bool`

GetIsSponsor returns the IsSponsor field if non-nil, zero value otherwise.

### GetIsSponsorOk

`func (o *RegistrarInformationV3) GetIsSponsorOk() (*bool, bool)`

GetIsSponsorOk returns a tuple with the IsSponsor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSponsor

`func (o *RegistrarInformationV3) SetIsSponsor(v bool)`

SetIsSponsor sets IsSponsor field to given value.

### HasIsSponsor

`func (o *RegistrarInformationV3) HasIsSponsor() bool`

HasIsSponsor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


