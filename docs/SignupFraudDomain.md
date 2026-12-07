# SignupFraudDomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | The email&#39;s domain. | [optional] 
**IsTrustedProvider** | Pointer to **bool** | Well-established email provider. | [optional] 
**IsKnownAbusive** | Pointer to **bool** | Known disposable or abusive email provider (a hard block). | [optional] 
**Registered** | Pointer to **bool** | The domain is registered. | [optional] 
**CreatedDate** | Pointer to **string** | Registration date. | [optional] 
**UpdatedDate** | Pointer to **string** | Last update of the registration. | [optional] 
**ExpiryDate** | Pointer to **string** | Expiry date. | [optional] 
**AgeDays** | Pointer to **int32** | Days since registration. | [optional] 
**Registrar** | Pointer to **string** | Registrar name. | [optional] 
**PrivacyWhois** | Pointer to **bool** | The registrant is hidden or redacted. | [optional] 
**MxRecords** | Pointer to **[]string** | The domain&#39;s mail servers. | [optional] 
**MxProvider** | Pointer to **string** | Mail provider recognised from the MX records, such as google, microsoft, zoho, proofpoint. | [optional] 
**HasNullMx** | Pointer to **bool** | The domain publishes a null MX and accepts no email (a hard block). | [optional] 
**DisposableMxHost** | Pointer to **string** | The mail server shared with known disposable services, when one is found. | [optional] 
**HasSpf** | Pointer to **bool** | The domain publishes an SPF record. | [optional] 
**HasDmarc** | Pointer to **bool** | The domain publishes a DMARC record. | [optional] 
**DmarcPolicy** | Pointer to **string** | The DMARC policy, when DMARC exists. | [optional] 
**IsRiskyTld** | Pointer to **bool** | The TLD is frequently abused. | [optional] 
**IsSpamListed** | Pointer to **bool** | The domain is listed in spam databases. | [optional] 
**Reputation** | Pointer to [**SignupFraudDomainReputation**](SignupFraudDomainReputation.md) |  | [optional] 

## Methods

### NewSignupFraudDomain

`func NewSignupFraudDomain() *SignupFraudDomain`

NewSignupFraudDomain instantiates a new SignupFraudDomain object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSignupFraudDomainWithDefaults

`func NewSignupFraudDomainWithDefaults() *SignupFraudDomain`

NewSignupFraudDomainWithDefaults instantiates a new SignupFraudDomain object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *SignupFraudDomain) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SignupFraudDomain) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SignupFraudDomain) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *SignupFraudDomain) HasName() bool`

HasName returns a boolean if a field has been set.

### GetIsTrustedProvider

`func (o *SignupFraudDomain) GetIsTrustedProvider() bool`

GetIsTrustedProvider returns the IsTrustedProvider field if non-nil, zero value otherwise.

### GetIsTrustedProviderOk

`func (o *SignupFraudDomain) GetIsTrustedProviderOk() (*bool, bool)`

GetIsTrustedProviderOk returns a tuple with the IsTrustedProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsTrustedProvider

`func (o *SignupFraudDomain) SetIsTrustedProvider(v bool)`

SetIsTrustedProvider sets IsTrustedProvider field to given value.

### HasIsTrustedProvider

`func (o *SignupFraudDomain) HasIsTrustedProvider() bool`

HasIsTrustedProvider returns a boolean if a field has been set.

### GetIsKnownAbusive

`func (o *SignupFraudDomain) GetIsKnownAbusive() bool`

GetIsKnownAbusive returns the IsKnownAbusive field if non-nil, zero value otherwise.

### GetIsKnownAbusiveOk

`func (o *SignupFraudDomain) GetIsKnownAbusiveOk() (*bool, bool)`

GetIsKnownAbusiveOk returns a tuple with the IsKnownAbusive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsKnownAbusive

`func (o *SignupFraudDomain) SetIsKnownAbusive(v bool)`

SetIsKnownAbusive sets IsKnownAbusive field to given value.

### HasIsKnownAbusive

`func (o *SignupFraudDomain) HasIsKnownAbusive() bool`

HasIsKnownAbusive returns a boolean if a field has been set.

### GetRegistered

`func (o *SignupFraudDomain) GetRegistered() bool`

GetRegistered returns the Registered field if non-nil, zero value otherwise.

### GetRegisteredOk

`func (o *SignupFraudDomain) GetRegisteredOk() (*bool, bool)`

GetRegisteredOk returns a tuple with the Registered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistered

`func (o *SignupFraudDomain) SetRegistered(v bool)`

SetRegistered sets Registered field to given value.

### HasRegistered

`func (o *SignupFraudDomain) HasRegistered() bool`

HasRegistered returns a boolean if a field has been set.

### GetCreatedDate

`func (o *SignupFraudDomain) GetCreatedDate() string`

GetCreatedDate returns the CreatedDate field if non-nil, zero value otherwise.

### GetCreatedDateOk

`func (o *SignupFraudDomain) GetCreatedDateOk() (*string, bool)`

GetCreatedDateOk returns a tuple with the CreatedDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedDate

`func (o *SignupFraudDomain) SetCreatedDate(v string)`

SetCreatedDate sets CreatedDate field to given value.

### HasCreatedDate

`func (o *SignupFraudDomain) HasCreatedDate() bool`

HasCreatedDate returns a boolean if a field has been set.

### GetUpdatedDate

`func (o *SignupFraudDomain) GetUpdatedDate() string`

GetUpdatedDate returns the UpdatedDate field if non-nil, zero value otherwise.

### GetUpdatedDateOk

`func (o *SignupFraudDomain) GetUpdatedDateOk() (*string, bool)`

GetUpdatedDateOk returns a tuple with the UpdatedDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedDate

`func (o *SignupFraudDomain) SetUpdatedDate(v string)`

SetUpdatedDate sets UpdatedDate field to given value.

### HasUpdatedDate

`func (o *SignupFraudDomain) HasUpdatedDate() bool`

HasUpdatedDate returns a boolean if a field has been set.

### GetExpiryDate

`func (o *SignupFraudDomain) GetExpiryDate() string`

GetExpiryDate returns the ExpiryDate field if non-nil, zero value otherwise.

### GetExpiryDateOk

`func (o *SignupFraudDomain) GetExpiryDateOk() (*string, bool)`

GetExpiryDateOk returns a tuple with the ExpiryDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiryDate

`func (o *SignupFraudDomain) SetExpiryDate(v string)`

SetExpiryDate sets ExpiryDate field to given value.

### HasExpiryDate

`func (o *SignupFraudDomain) HasExpiryDate() bool`

HasExpiryDate returns a boolean if a field has been set.

### GetAgeDays

`func (o *SignupFraudDomain) GetAgeDays() int32`

GetAgeDays returns the AgeDays field if non-nil, zero value otherwise.

### GetAgeDaysOk

`func (o *SignupFraudDomain) GetAgeDaysOk() (*int32, bool)`

GetAgeDaysOk returns a tuple with the AgeDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgeDays

`func (o *SignupFraudDomain) SetAgeDays(v int32)`

SetAgeDays sets AgeDays field to given value.

### HasAgeDays

`func (o *SignupFraudDomain) HasAgeDays() bool`

HasAgeDays returns a boolean if a field has been set.

### GetRegistrar

`func (o *SignupFraudDomain) GetRegistrar() string`

GetRegistrar returns the Registrar field if non-nil, zero value otherwise.

### GetRegistrarOk

`func (o *SignupFraudDomain) GetRegistrarOk() (*string, bool)`

GetRegistrarOk returns a tuple with the Registrar field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrar

`func (o *SignupFraudDomain) SetRegistrar(v string)`

SetRegistrar sets Registrar field to given value.

### HasRegistrar

`func (o *SignupFraudDomain) HasRegistrar() bool`

HasRegistrar returns a boolean if a field has been set.

### GetPrivacyWhois

`func (o *SignupFraudDomain) GetPrivacyWhois() bool`

GetPrivacyWhois returns the PrivacyWhois field if non-nil, zero value otherwise.

### GetPrivacyWhoisOk

`func (o *SignupFraudDomain) GetPrivacyWhoisOk() (*bool, bool)`

GetPrivacyWhoisOk returns a tuple with the PrivacyWhois field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivacyWhois

`func (o *SignupFraudDomain) SetPrivacyWhois(v bool)`

SetPrivacyWhois sets PrivacyWhois field to given value.

### HasPrivacyWhois

`func (o *SignupFraudDomain) HasPrivacyWhois() bool`

HasPrivacyWhois returns a boolean if a field has been set.

### GetMxRecords

`func (o *SignupFraudDomain) GetMxRecords() []string`

GetMxRecords returns the MxRecords field if non-nil, zero value otherwise.

### GetMxRecordsOk

`func (o *SignupFraudDomain) GetMxRecordsOk() (*[]string, bool)`

GetMxRecordsOk returns a tuple with the MxRecords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMxRecords

`func (o *SignupFraudDomain) SetMxRecords(v []string)`

SetMxRecords sets MxRecords field to given value.

### HasMxRecords

`func (o *SignupFraudDomain) HasMxRecords() bool`

HasMxRecords returns a boolean if a field has been set.

### GetMxProvider

`func (o *SignupFraudDomain) GetMxProvider() string`

GetMxProvider returns the MxProvider field if non-nil, zero value otherwise.

### GetMxProviderOk

`func (o *SignupFraudDomain) GetMxProviderOk() (*string, bool)`

GetMxProviderOk returns a tuple with the MxProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMxProvider

`func (o *SignupFraudDomain) SetMxProvider(v string)`

SetMxProvider sets MxProvider field to given value.

### HasMxProvider

`func (o *SignupFraudDomain) HasMxProvider() bool`

HasMxProvider returns a boolean if a field has been set.

### GetHasNullMx

`func (o *SignupFraudDomain) GetHasNullMx() bool`

GetHasNullMx returns the HasNullMx field if non-nil, zero value otherwise.

### GetHasNullMxOk

`func (o *SignupFraudDomain) GetHasNullMxOk() (*bool, bool)`

GetHasNullMxOk returns a tuple with the HasNullMx field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasNullMx

`func (o *SignupFraudDomain) SetHasNullMx(v bool)`

SetHasNullMx sets HasNullMx field to given value.

### HasHasNullMx

`func (o *SignupFraudDomain) HasHasNullMx() bool`

HasHasNullMx returns a boolean if a field has been set.

### GetDisposableMxHost

`func (o *SignupFraudDomain) GetDisposableMxHost() string`

GetDisposableMxHost returns the DisposableMxHost field if non-nil, zero value otherwise.

### GetDisposableMxHostOk

`func (o *SignupFraudDomain) GetDisposableMxHostOk() (*string, bool)`

GetDisposableMxHostOk returns a tuple with the DisposableMxHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisposableMxHost

`func (o *SignupFraudDomain) SetDisposableMxHost(v string)`

SetDisposableMxHost sets DisposableMxHost field to given value.

### HasDisposableMxHost

`func (o *SignupFraudDomain) HasDisposableMxHost() bool`

HasDisposableMxHost returns a boolean if a field has been set.

### GetHasSpf

`func (o *SignupFraudDomain) GetHasSpf() bool`

GetHasSpf returns the HasSpf field if non-nil, zero value otherwise.

### GetHasSpfOk

`func (o *SignupFraudDomain) GetHasSpfOk() (*bool, bool)`

GetHasSpfOk returns a tuple with the HasSpf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasSpf

`func (o *SignupFraudDomain) SetHasSpf(v bool)`

SetHasSpf sets HasSpf field to given value.

### HasHasSpf

`func (o *SignupFraudDomain) HasHasSpf() bool`

HasHasSpf returns a boolean if a field has been set.

### GetHasDmarc

`func (o *SignupFraudDomain) GetHasDmarc() bool`

GetHasDmarc returns the HasDmarc field if non-nil, zero value otherwise.

### GetHasDmarcOk

`func (o *SignupFraudDomain) GetHasDmarcOk() (*bool, bool)`

GetHasDmarcOk returns a tuple with the HasDmarc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasDmarc

`func (o *SignupFraudDomain) SetHasDmarc(v bool)`

SetHasDmarc sets HasDmarc field to given value.

### HasHasDmarc

`func (o *SignupFraudDomain) HasHasDmarc() bool`

HasHasDmarc returns a boolean if a field has been set.

### GetDmarcPolicy

`func (o *SignupFraudDomain) GetDmarcPolicy() string`

GetDmarcPolicy returns the DmarcPolicy field if non-nil, zero value otherwise.

### GetDmarcPolicyOk

`func (o *SignupFraudDomain) GetDmarcPolicyOk() (*string, bool)`

GetDmarcPolicyOk returns a tuple with the DmarcPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDmarcPolicy

`func (o *SignupFraudDomain) SetDmarcPolicy(v string)`

SetDmarcPolicy sets DmarcPolicy field to given value.

### HasDmarcPolicy

`func (o *SignupFraudDomain) HasDmarcPolicy() bool`

HasDmarcPolicy returns a boolean if a field has been set.

### GetIsRiskyTld

`func (o *SignupFraudDomain) GetIsRiskyTld() bool`

GetIsRiskyTld returns the IsRiskyTld field if non-nil, zero value otherwise.

### GetIsRiskyTldOk

`func (o *SignupFraudDomain) GetIsRiskyTldOk() (*bool, bool)`

GetIsRiskyTldOk returns a tuple with the IsRiskyTld field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRiskyTld

`func (o *SignupFraudDomain) SetIsRiskyTld(v bool)`

SetIsRiskyTld sets IsRiskyTld field to given value.

### HasIsRiskyTld

`func (o *SignupFraudDomain) HasIsRiskyTld() bool`

HasIsRiskyTld returns a boolean if a field has been set.

### GetIsSpamListed

`func (o *SignupFraudDomain) GetIsSpamListed() bool`

GetIsSpamListed returns the IsSpamListed field if non-nil, zero value otherwise.

### GetIsSpamListedOk

`func (o *SignupFraudDomain) GetIsSpamListedOk() (*bool, bool)`

GetIsSpamListedOk returns a tuple with the IsSpamListed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSpamListed

`func (o *SignupFraudDomain) SetIsSpamListed(v bool)`

SetIsSpamListed sets IsSpamListed field to given value.

### HasIsSpamListed

`func (o *SignupFraudDomain) HasIsSpamListed() bool`

HasIsSpamListed returns a boolean if a field has been set.

### GetReputation

`func (o *SignupFraudDomain) GetReputation() SignupFraudDomainReputation`

GetReputation returns the Reputation field if non-nil, zero value otherwise.

### GetReputationOk

`func (o *SignupFraudDomain) GetReputationOk() (*SignupFraudDomainReputation, bool)`

GetReputationOk returns a tuple with the Reputation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReputation

`func (o *SignupFraudDomain) SetReputation(v SignupFraudDomainReputation)`

SetReputation sets Reputation field to given value.

### HasReputation

`func (o *SignupFraudDomain) HasReputation() bool`

HasReputation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


