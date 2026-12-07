# SignupFraudResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RequestId** | Pointer to **string** | ID of this check. Quote it when you contact support about a result. | [optional] 
**Verdict** | Pointer to **string** | The decision for this signup. allow: let it through. review: add a step (email verification, CAPTCHA, phone check, or hold free credits). block: refuse it, or create the account without trial credits. | [optional] 
**RiskScore** | Pointer to **int32** | Sum of the weights of the reasons that fired, capped to 0 to 100. Hard-block reasons set it to 100. | [optional] 
**RiskLevel** | Pointer to **string** | low (0 to 39), medium (40 to 69) or high (70 to 100). | [optional] 
**Reasons** | Pointer to [**[]SignupFraudReason**](SignupFraudReason.md) | Every signal that fired, hard blocks first, then by weight. Empty when nothing fired. | [optional] 
**Email** | Pointer to [**SignupFraudEmail**](SignupFraudEmail.md) |  | [optional] 
**Domain** | Pointer to [**SignupFraudDomain**](SignupFraudDomain.md) |  | [optional] 
**Ip** | Pointer to [**SignupFraudIp**](SignupFraudIp.md) |  | [optional] 

## Methods

### NewSignupFraudResponse

`func NewSignupFraudResponse() *SignupFraudResponse`

NewSignupFraudResponse instantiates a new SignupFraudResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSignupFraudResponseWithDefaults

`func NewSignupFraudResponseWithDefaults() *SignupFraudResponse`

NewSignupFraudResponseWithDefaults instantiates a new SignupFraudResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRequestId

`func (o *SignupFraudResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *SignupFraudResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *SignupFraudResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *SignupFraudResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.

### GetVerdict

`func (o *SignupFraudResponse) GetVerdict() string`

GetVerdict returns the Verdict field if non-nil, zero value otherwise.

### GetVerdictOk

`func (o *SignupFraudResponse) GetVerdictOk() (*string, bool)`

GetVerdictOk returns a tuple with the Verdict field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerdict

`func (o *SignupFraudResponse) SetVerdict(v string)`

SetVerdict sets Verdict field to given value.

### HasVerdict

`func (o *SignupFraudResponse) HasVerdict() bool`

HasVerdict returns a boolean if a field has been set.

### GetRiskScore

`func (o *SignupFraudResponse) GetRiskScore() int32`

GetRiskScore returns the RiskScore field if non-nil, zero value otherwise.

### GetRiskScoreOk

`func (o *SignupFraudResponse) GetRiskScoreOk() (*int32, bool)`

GetRiskScoreOk returns a tuple with the RiskScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRiskScore

`func (o *SignupFraudResponse) SetRiskScore(v int32)`

SetRiskScore sets RiskScore field to given value.

### HasRiskScore

`func (o *SignupFraudResponse) HasRiskScore() bool`

HasRiskScore returns a boolean if a field has been set.

### GetRiskLevel

`func (o *SignupFraudResponse) GetRiskLevel() string`

GetRiskLevel returns the RiskLevel field if non-nil, zero value otherwise.

### GetRiskLevelOk

`func (o *SignupFraudResponse) GetRiskLevelOk() (*string, bool)`

GetRiskLevelOk returns a tuple with the RiskLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRiskLevel

`func (o *SignupFraudResponse) SetRiskLevel(v string)`

SetRiskLevel sets RiskLevel field to given value.

### HasRiskLevel

`func (o *SignupFraudResponse) HasRiskLevel() bool`

HasRiskLevel returns a boolean if a field has been set.

### GetReasons

`func (o *SignupFraudResponse) GetReasons() []SignupFraudReason`

GetReasons returns the Reasons field if non-nil, zero value otherwise.

### GetReasonsOk

`func (o *SignupFraudResponse) GetReasonsOk() (*[]SignupFraudReason, bool)`

GetReasonsOk returns a tuple with the Reasons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReasons

`func (o *SignupFraudResponse) SetReasons(v []SignupFraudReason)`

SetReasons sets Reasons field to given value.

### HasReasons

`func (o *SignupFraudResponse) HasReasons() bool`

HasReasons returns a boolean if a field has been set.

### GetEmail

`func (o *SignupFraudResponse) GetEmail() SignupFraudEmail`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *SignupFraudResponse) GetEmailOk() (*SignupFraudEmail, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *SignupFraudResponse) SetEmail(v SignupFraudEmail)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *SignupFraudResponse) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetDomain

`func (o *SignupFraudResponse) GetDomain() SignupFraudDomain`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *SignupFraudResponse) GetDomainOk() (*SignupFraudDomain, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *SignupFraudResponse) SetDomain(v SignupFraudDomain)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *SignupFraudResponse) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetIp

`func (o *SignupFraudResponse) GetIp() SignupFraudIp`

GetIp returns the Ip field if non-nil, zero value otherwise.

### GetIpOk

`func (o *SignupFraudResponse) GetIpOk() (*SignupFraudIp, bool)`

GetIpOk returns a tuple with the Ip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIp

`func (o *SignupFraudResponse) SetIp(v SignupFraudIp)`

SetIp sets Ip field to given value.

### HasIp

`func (o *SignupFraudResponse) HasIp() bool`

HasIp returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


