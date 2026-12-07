# WhoisRecordV3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | Pointer to **string** |  | [optional] 
**QueryTime** | Pointer to **string** | yyyy-MM-dd HH:mm:ss | [optional] 
**SecureDns** | Pointer to **bool** |  | [optional] 
**DomainHandle** | Pointer to **string** |  | [optional] 
**CreateDate** | Pointer to **string** |  | [optional] 
**UpdateDate** | Pointer to **string** |  | [optional] 
**ExpiryDate** | Pointer to **string** |  | [optional] 
**DomainRegistrar** | Pointer to [**RegistrarInformationV3**](RegistrarInformationV3.md) |  | [optional] 
**ResellerContact** | Pointer to [**ResellerContactV3**](ResellerContactV3.md) |  | [optional] 
**RegistrantContact** | Pointer to [**ContactV3**](ContactV3.md) |  | [optional] 
**AdministrativeContact** | Pointer to [**ContactV3**](ContactV3.md) |  | [optional] 
**TechnicalContact** | Pointer to [**ContactV3**](ContactV3.md) |  | [optional] 
**BillingContact** | Pointer to [**ContactV3**](ContactV3.md) |  | [optional] 
**EligibilityInfo** | Pointer to [**EligibilityInfoV3**](EligibilityInfoV3.md) |  | [optional] 
**AbuseContact** | Pointer to [**RegistrarInformationV3**](RegistrarInformationV3.md) |  | [optional] 
**NameServers** | Pointer to **[]string** |  | [optional] 
**DomainStatus** | Pointer to **[]string** |  | [optional] 

## Methods

### NewWhoisRecordV3

`func NewWhoisRecordV3() *WhoisRecordV3`

NewWhoisRecordV3 instantiates a new WhoisRecordV3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWhoisRecordV3WithDefaults

`func NewWhoisRecordV3WithDefaults() *WhoisRecordV3`

NewWhoisRecordV3WithDefaults instantiates a new WhoisRecordV3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomainName

`func (o *WhoisRecordV3) GetDomainName() string`

GetDomainName returns the DomainName field if non-nil, zero value otherwise.

### GetDomainNameOk

`func (o *WhoisRecordV3) GetDomainNameOk() (*string, bool)`

GetDomainNameOk returns a tuple with the DomainName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainName

`func (o *WhoisRecordV3) SetDomainName(v string)`

SetDomainName sets DomainName field to given value.

### HasDomainName

`func (o *WhoisRecordV3) HasDomainName() bool`

HasDomainName returns a boolean if a field has been set.

### GetQueryTime

`func (o *WhoisRecordV3) GetQueryTime() string`

GetQueryTime returns the QueryTime field if non-nil, zero value otherwise.

### GetQueryTimeOk

`func (o *WhoisRecordV3) GetQueryTimeOk() (*string, bool)`

GetQueryTimeOk returns a tuple with the QueryTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueryTime

`func (o *WhoisRecordV3) SetQueryTime(v string)`

SetQueryTime sets QueryTime field to given value.

### HasQueryTime

`func (o *WhoisRecordV3) HasQueryTime() bool`

HasQueryTime returns a boolean if a field has been set.

### GetSecureDns

`func (o *WhoisRecordV3) GetSecureDns() bool`

GetSecureDns returns the SecureDns field if non-nil, zero value otherwise.

### GetSecureDnsOk

`func (o *WhoisRecordV3) GetSecureDnsOk() (*bool, bool)`

GetSecureDnsOk returns a tuple with the SecureDns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecureDns

`func (o *WhoisRecordV3) SetSecureDns(v bool)`

SetSecureDns sets SecureDns field to given value.

### HasSecureDns

`func (o *WhoisRecordV3) HasSecureDns() bool`

HasSecureDns returns a boolean if a field has been set.

### GetDomainHandle

`func (o *WhoisRecordV3) GetDomainHandle() string`

GetDomainHandle returns the DomainHandle field if non-nil, zero value otherwise.

### GetDomainHandleOk

`func (o *WhoisRecordV3) GetDomainHandleOk() (*string, bool)`

GetDomainHandleOk returns a tuple with the DomainHandle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainHandle

`func (o *WhoisRecordV3) SetDomainHandle(v string)`

SetDomainHandle sets DomainHandle field to given value.

### HasDomainHandle

`func (o *WhoisRecordV3) HasDomainHandle() bool`

HasDomainHandle returns a boolean if a field has been set.

### GetCreateDate

`func (o *WhoisRecordV3) GetCreateDate() string`

GetCreateDate returns the CreateDate field if non-nil, zero value otherwise.

### GetCreateDateOk

`func (o *WhoisRecordV3) GetCreateDateOk() (*string, bool)`

GetCreateDateOk returns a tuple with the CreateDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreateDate

`func (o *WhoisRecordV3) SetCreateDate(v string)`

SetCreateDate sets CreateDate field to given value.

### HasCreateDate

`func (o *WhoisRecordV3) HasCreateDate() bool`

HasCreateDate returns a boolean if a field has been set.

### GetUpdateDate

`func (o *WhoisRecordV3) GetUpdateDate() string`

GetUpdateDate returns the UpdateDate field if non-nil, zero value otherwise.

### GetUpdateDateOk

`func (o *WhoisRecordV3) GetUpdateDateOk() (*string, bool)`

GetUpdateDateOk returns a tuple with the UpdateDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdateDate

`func (o *WhoisRecordV3) SetUpdateDate(v string)`

SetUpdateDate sets UpdateDate field to given value.

### HasUpdateDate

`func (o *WhoisRecordV3) HasUpdateDate() bool`

HasUpdateDate returns a boolean if a field has been set.

### GetExpiryDate

`func (o *WhoisRecordV3) GetExpiryDate() string`

GetExpiryDate returns the ExpiryDate field if non-nil, zero value otherwise.

### GetExpiryDateOk

`func (o *WhoisRecordV3) GetExpiryDateOk() (*string, bool)`

GetExpiryDateOk returns a tuple with the ExpiryDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiryDate

`func (o *WhoisRecordV3) SetExpiryDate(v string)`

SetExpiryDate sets ExpiryDate field to given value.

### HasExpiryDate

`func (o *WhoisRecordV3) HasExpiryDate() bool`

HasExpiryDate returns a boolean if a field has been set.

### GetDomainRegistrar

`func (o *WhoisRecordV3) GetDomainRegistrar() RegistrarInformationV3`

GetDomainRegistrar returns the DomainRegistrar field if non-nil, zero value otherwise.

### GetDomainRegistrarOk

`func (o *WhoisRecordV3) GetDomainRegistrarOk() (*RegistrarInformationV3, bool)`

GetDomainRegistrarOk returns a tuple with the DomainRegistrar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainRegistrar

`func (o *WhoisRecordV3) SetDomainRegistrar(v RegistrarInformationV3)`

SetDomainRegistrar sets DomainRegistrar field to given value.

### HasDomainRegistrar

`func (o *WhoisRecordV3) HasDomainRegistrar() bool`

HasDomainRegistrar returns a boolean if a field has been set.

### GetResellerContact

`func (o *WhoisRecordV3) GetResellerContact() ResellerContactV3`

GetResellerContact returns the ResellerContact field if non-nil, zero value otherwise.

### GetResellerContactOk

`func (o *WhoisRecordV3) GetResellerContactOk() (*ResellerContactV3, bool)`

GetResellerContactOk returns a tuple with the ResellerContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResellerContact

`func (o *WhoisRecordV3) SetResellerContact(v ResellerContactV3)`

SetResellerContact sets ResellerContact field to given value.

### HasResellerContact

`func (o *WhoisRecordV3) HasResellerContact() bool`

HasResellerContact returns a boolean if a field has been set.

### GetRegistrantContact

`func (o *WhoisRecordV3) GetRegistrantContact() ContactV3`

GetRegistrantContact returns the RegistrantContact field if non-nil, zero value otherwise.

### GetRegistrantContactOk

`func (o *WhoisRecordV3) GetRegistrantContactOk() (*ContactV3, bool)`

GetRegistrantContactOk returns a tuple with the RegistrantContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrantContact

`func (o *WhoisRecordV3) SetRegistrantContact(v ContactV3)`

SetRegistrantContact sets RegistrantContact field to given value.

### HasRegistrantContact

`func (o *WhoisRecordV3) HasRegistrantContact() bool`

HasRegistrantContact returns a boolean if a field has been set.

### GetAdministrativeContact

`func (o *WhoisRecordV3) GetAdministrativeContact() ContactV3`

GetAdministrativeContact returns the AdministrativeContact field if non-nil, zero value otherwise.

### GetAdministrativeContactOk

`func (o *WhoisRecordV3) GetAdministrativeContactOk() (*ContactV3, bool)`

GetAdministrativeContactOk returns a tuple with the AdministrativeContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdministrativeContact

`func (o *WhoisRecordV3) SetAdministrativeContact(v ContactV3)`

SetAdministrativeContact sets AdministrativeContact field to given value.

### HasAdministrativeContact

`func (o *WhoisRecordV3) HasAdministrativeContact() bool`

HasAdministrativeContact returns a boolean if a field has been set.

### GetTechnicalContact

`func (o *WhoisRecordV3) GetTechnicalContact() ContactV3`

GetTechnicalContact returns the TechnicalContact field if non-nil, zero value otherwise.

### GetTechnicalContactOk

`func (o *WhoisRecordV3) GetTechnicalContactOk() (*ContactV3, bool)`

GetTechnicalContactOk returns a tuple with the TechnicalContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTechnicalContact

`func (o *WhoisRecordV3) SetTechnicalContact(v ContactV3)`

SetTechnicalContact sets TechnicalContact field to given value.

### HasTechnicalContact

`func (o *WhoisRecordV3) HasTechnicalContact() bool`

HasTechnicalContact returns a boolean if a field has been set.

### GetBillingContact

`func (o *WhoisRecordV3) GetBillingContact() ContactV3`

GetBillingContact returns the BillingContact field if non-nil, zero value otherwise.

### GetBillingContactOk

`func (o *WhoisRecordV3) GetBillingContactOk() (*ContactV3, bool)`

GetBillingContactOk returns a tuple with the BillingContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillingContact

`func (o *WhoisRecordV3) SetBillingContact(v ContactV3)`

SetBillingContact sets BillingContact field to given value.

### HasBillingContact

`func (o *WhoisRecordV3) HasBillingContact() bool`

HasBillingContact returns a boolean if a field has been set.

### GetEligibilityInfo

`func (o *WhoisRecordV3) GetEligibilityInfo() EligibilityInfoV3`

GetEligibilityInfo returns the EligibilityInfo field if non-nil, zero value otherwise.

### GetEligibilityInfoOk

`func (o *WhoisRecordV3) GetEligibilityInfoOk() (*EligibilityInfoV3, bool)`

GetEligibilityInfoOk returns a tuple with the EligibilityInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEligibilityInfo

`func (o *WhoisRecordV3) SetEligibilityInfo(v EligibilityInfoV3)`

SetEligibilityInfo sets EligibilityInfo field to given value.

### HasEligibilityInfo

`func (o *WhoisRecordV3) HasEligibilityInfo() bool`

HasEligibilityInfo returns a boolean if a field has been set.

### GetAbuseContact

`func (o *WhoisRecordV3) GetAbuseContact() RegistrarInformationV3`

GetAbuseContact returns the AbuseContact field if non-nil, zero value otherwise.

### GetAbuseContactOk

`func (o *WhoisRecordV3) GetAbuseContactOk() (*RegistrarInformationV3, bool)`

GetAbuseContactOk returns a tuple with the AbuseContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbuseContact

`func (o *WhoisRecordV3) SetAbuseContact(v RegistrarInformationV3)`

SetAbuseContact sets AbuseContact field to given value.

### HasAbuseContact

`func (o *WhoisRecordV3) HasAbuseContact() bool`

HasAbuseContact returns a boolean if a field has been set.

### GetNameServers

`func (o *WhoisRecordV3) GetNameServers() []string`

GetNameServers returns the NameServers field if non-nil, zero value otherwise.

### GetNameServersOk

`func (o *WhoisRecordV3) GetNameServersOk() (*[]string, bool)`

GetNameServersOk returns a tuple with the NameServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNameServers

`func (o *WhoisRecordV3) SetNameServers(v []string)`

SetNameServers sets NameServers field to given value.

### HasNameServers

`func (o *WhoisRecordV3) HasNameServers() bool`

HasNameServers returns a boolean if a field has been set.

### GetDomainStatus

`func (o *WhoisRecordV3) GetDomainStatus() []string`

GetDomainStatus returns the DomainStatus field if non-nil, zero value otherwise.

### GetDomainStatusOk

`func (o *WhoisRecordV3) GetDomainStatusOk() (*[]string, bool)`

GetDomainStatusOk returns a tuple with the DomainStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainStatus

`func (o *WhoisRecordV3) SetDomainStatus(v []string)`

SetDomainStatus sets DomainStatus field to given value.

### HasDomainStatus

`func (o *WhoisRecordV3) HasDomainStatus() bool`

HasDomainStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


