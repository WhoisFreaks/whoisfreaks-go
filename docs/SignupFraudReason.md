# SignupFraudReason

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | Pointer to **string** | Stable identifier your systems can key off, e.g. tor_network or disposable_domain. | [optional] 
**Severity** | Pointer to **string** | critical for hard blocks; otherwise from the weight: high (30 or more), medium (15 to 29), low (1 to 14), info (0 or negative). | [optional] 
**Weight** | Pointer to **int32** | Points this reason adds to risk_score. Negative for trust signals; 100 for hard blocks. | [optional] 
**Description** | Pointer to **string** | Plain-English explanation of the code. | [optional] 
**Evidence** | Pointer to **string** | The data behind the reason, such as the domain&#39;s creation date or the IP. Omitted when there is nothing to show. | [optional] 

## Methods

### NewSignupFraudReason

`func NewSignupFraudReason() *SignupFraudReason`

NewSignupFraudReason instantiates a new SignupFraudReason object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSignupFraudReasonWithDefaults

`func NewSignupFraudReasonWithDefaults() *SignupFraudReason`

NewSignupFraudReasonWithDefaults instantiates a new SignupFraudReason object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *SignupFraudReason) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *SignupFraudReason) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *SignupFraudReason) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *SignupFraudReason) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetSeverity

`func (o *SignupFraudReason) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *SignupFraudReason) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *SignupFraudReason) SetSeverity(v string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *SignupFraudReason) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### GetWeight

`func (o *SignupFraudReason) GetWeight() int32`

GetWeight returns the Weight field if non-nil, zero value otherwise.

### GetWeightOk

`func (o *SignupFraudReason) GetWeightOk() (*int32, bool)`

GetWeightOk returns a tuple with the Weight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeight

`func (o *SignupFraudReason) SetWeight(v int32)`

SetWeight sets Weight field to given value.

### HasWeight

`func (o *SignupFraudReason) HasWeight() bool`

HasWeight returns a boolean if a field has been set.

### GetDescription

`func (o *SignupFraudReason) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SignupFraudReason) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SignupFraudReason) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SignupFraudReason) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEvidence

`func (o *SignupFraudReason) GetEvidence() string`

GetEvidence returns the Evidence field if non-nil, zero value otherwise.

### GetEvidenceOk

`func (o *SignupFraudReason) GetEvidenceOk() (*string, bool)`

GetEvidenceOk returns a tuple with the Evidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidence

`func (o *SignupFraudReason) SetEvidence(v string)`

SetEvidence sets Evidence field to given value.

### HasEvidence

`func (o *SignupFraudReason) HasEvidence() bool`

HasEvidence returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


