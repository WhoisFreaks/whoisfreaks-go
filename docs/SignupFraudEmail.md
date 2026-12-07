# SignupFraudEmail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | Pointer to **string** | The address as sent. | [optional] 
**Normalized** | Pointer to **string** | The address with +tags removed (and dots removed for Gmail). | [optional] 
**IsFreeProvider** | Pointer to **bool** | The domain is a free mail provider such as Gmail or Outlook. | [optional] 
**IsDisposable** | Pointer to **bool** | The domain is a disposable or temporary email service. | [optional] 
**IsRole** | Pointer to **bool** | Role or shared address (admin@, info@, support@...). | [optional] 
**IsSubaddressed** | Pointer to **bool** | The address uses a +tag. | [optional] 
**IsRelay** | Pointer to **bool** | Privacy relay or alias, such as Apple Hide My Email. | [optional] 
**UsernameRandomScore** | Pointer to **float32** | 0 to 1, how machine-generated the username looks. Higher is more random. | [optional] 
**DidYouMean** | Pointer to **string** | The likely intended address when the domain looks like a typo of a popular mail domain. Present only then. | [optional] 
**Deliverability** | Pointer to **string** | Result of the mailbox check. Present only when the mailbox was checked. | [optional] 
**IsCatchAll** | Pointer to **bool** | The domain accepts mail for any address. Mailbox check only. | [optional] 
**IsMailboxFull** | Pointer to **bool** | The mailbox is full, often a sign it is abandoned. Mailbox check only. | [optional] 

## Methods

### NewSignupFraudEmail

`func NewSignupFraudEmail() *SignupFraudEmail`

NewSignupFraudEmail instantiates a new SignupFraudEmail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSignupFraudEmailWithDefaults

`func NewSignupFraudEmailWithDefaults() *SignupFraudEmail`

NewSignupFraudEmailWithDefaults instantiates a new SignupFraudEmail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddress

`func (o *SignupFraudEmail) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *SignupFraudEmail) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *SignupFraudEmail) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *SignupFraudEmail) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### GetNormalized

`func (o *SignupFraudEmail) GetNormalized() string`

GetNormalized returns the Normalized field if non-nil, zero value otherwise.

### GetNormalizedOk

`func (o *SignupFraudEmail) GetNormalizedOk() (*string, bool)`

GetNormalizedOk returns a tuple with the Normalized field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNormalized

`func (o *SignupFraudEmail) SetNormalized(v string)`

SetNormalized sets Normalized field to given value.

### HasNormalized

`func (o *SignupFraudEmail) HasNormalized() bool`

HasNormalized returns a boolean if a field has been set.

### GetIsFreeProvider

`func (o *SignupFraudEmail) GetIsFreeProvider() bool`

GetIsFreeProvider returns the IsFreeProvider field if non-nil, zero value otherwise.

### GetIsFreeProviderOk

`func (o *SignupFraudEmail) GetIsFreeProviderOk() (*bool, bool)`

GetIsFreeProviderOk returns a tuple with the IsFreeProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsFreeProvider

`func (o *SignupFraudEmail) SetIsFreeProvider(v bool)`

SetIsFreeProvider sets IsFreeProvider field to given value.

### HasIsFreeProvider

`func (o *SignupFraudEmail) HasIsFreeProvider() bool`

HasIsFreeProvider returns a boolean if a field has been set.

### GetIsDisposable

`func (o *SignupFraudEmail) GetIsDisposable() bool`

GetIsDisposable returns the IsDisposable field if non-nil, zero value otherwise.

### GetIsDisposableOk

`func (o *SignupFraudEmail) GetIsDisposableOk() (*bool, bool)`

GetIsDisposableOk returns a tuple with the IsDisposable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDisposable

`func (o *SignupFraudEmail) SetIsDisposable(v bool)`

SetIsDisposable sets IsDisposable field to given value.

### HasIsDisposable

`func (o *SignupFraudEmail) HasIsDisposable() bool`

HasIsDisposable returns a boolean if a field has been set.

### GetIsRole

`func (o *SignupFraudEmail) GetIsRole() bool`

GetIsRole returns the IsRole field if non-nil, zero value otherwise.

### GetIsRoleOk

`func (o *SignupFraudEmail) GetIsRoleOk() (*bool, bool)`

GetIsRoleOk returns a tuple with the IsRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRole

`func (o *SignupFraudEmail) SetIsRole(v bool)`

SetIsRole sets IsRole field to given value.

### HasIsRole

`func (o *SignupFraudEmail) HasIsRole() bool`

HasIsRole returns a boolean if a field has been set.

### GetIsSubaddressed

`func (o *SignupFraudEmail) GetIsSubaddressed() bool`

GetIsSubaddressed returns the IsSubaddressed field if non-nil, zero value otherwise.

### GetIsSubaddressedOk

`func (o *SignupFraudEmail) GetIsSubaddressedOk() (*bool, bool)`

GetIsSubaddressedOk returns a tuple with the IsSubaddressed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSubaddressed

`func (o *SignupFraudEmail) SetIsSubaddressed(v bool)`

SetIsSubaddressed sets IsSubaddressed field to given value.

### HasIsSubaddressed

`func (o *SignupFraudEmail) HasIsSubaddressed() bool`

HasIsSubaddressed returns a boolean if a field has been set.

### GetIsRelay

`func (o *SignupFraudEmail) GetIsRelay() bool`

GetIsRelay returns the IsRelay field if non-nil, zero value otherwise.

### GetIsRelayOk

`func (o *SignupFraudEmail) GetIsRelayOk() (*bool, bool)`

GetIsRelayOk returns a tuple with the IsRelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRelay

`func (o *SignupFraudEmail) SetIsRelay(v bool)`

SetIsRelay sets IsRelay field to given value.

### HasIsRelay

`func (o *SignupFraudEmail) HasIsRelay() bool`

HasIsRelay returns a boolean if a field has been set.

### GetUsernameRandomScore

`func (o *SignupFraudEmail) GetUsernameRandomScore() float32`

GetUsernameRandomScore returns the UsernameRandomScore field if non-nil, zero value otherwise.

### GetUsernameRandomScoreOk

`func (o *SignupFraudEmail) GetUsernameRandomScoreOk() (*float32, bool)`

GetUsernameRandomScoreOk returns a tuple with the UsernameRandomScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsernameRandomScore

`func (o *SignupFraudEmail) SetUsernameRandomScore(v float32)`

SetUsernameRandomScore sets UsernameRandomScore field to given value.

### HasUsernameRandomScore

`func (o *SignupFraudEmail) HasUsernameRandomScore() bool`

HasUsernameRandomScore returns a boolean if a field has been set.

### GetDidYouMean

`func (o *SignupFraudEmail) GetDidYouMean() string`

GetDidYouMean returns the DidYouMean field if non-nil, zero value otherwise.

### GetDidYouMeanOk

`func (o *SignupFraudEmail) GetDidYouMeanOk() (*string, bool)`

GetDidYouMeanOk returns a tuple with the DidYouMean field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDidYouMean

`func (o *SignupFraudEmail) SetDidYouMean(v string)`

SetDidYouMean sets DidYouMean field to given value.

### HasDidYouMean

`func (o *SignupFraudEmail) HasDidYouMean() bool`

HasDidYouMean returns a boolean if a field has been set.

### GetDeliverability

`func (o *SignupFraudEmail) GetDeliverability() string`

GetDeliverability returns the Deliverability field if non-nil, zero value otherwise.

### GetDeliverabilityOk

`func (o *SignupFraudEmail) GetDeliverabilityOk() (*string, bool)`

GetDeliverabilityOk returns a tuple with the Deliverability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliverability

`func (o *SignupFraudEmail) SetDeliverability(v string)`

SetDeliverability sets Deliverability field to given value.

### HasDeliverability

`func (o *SignupFraudEmail) HasDeliverability() bool`

HasDeliverability returns a boolean if a field has been set.

### GetIsCatchAll

`func (o *SignupFraudEmail) GetIsCatchAll() bool`

GetIsCatchAll returns the IsCatchAll field if non-nil, zero value otherwise.

### GetIsCatchAllOk

`func (o *SignupFraudEmail) GetIsCatchAllOk() (*bool, bool)`

GetIsCatchAllOk returns a tuple with the IsCatchAll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCatchAll

`func (o *SignupFraudEmail) SetIsCatchAll(v bool)`

SetIsCatchAll sets IsCatchAll field to given value.

### HasIsCatchAll

`func (o *SignupFraudEmail) HasIsCatchAll() bool`

HasIsCatchAll returns a boolean if a field has been set.

### GetIsMailboxFull

`func (o *SignupFraudEmail) GetIsMailboxFull() bool`

GetIsMailboxFull returns the IsMailboxFull field if non-nil, zero value otherwise.

### GetIsMailboxFullOk

`func (o *SignupFraudEmail) GetIsMailboxFullOk() (*bool, bool)`

GetIsMailboxFullOk returns a tuple with the IsMailboxFull field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsMailboxFull

`func (o *SignupFraudEmail) SetIsMailboxFull(v bool)`

SetIsMailboxFull sets IsMailboxFull field to given value.

### HasIsMailboxFull

`func (o *SignupFraudEmail) HasIsMailboxFull() bool`

HasIsMailboxFull returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


