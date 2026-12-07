# SignupFraudDomainReputation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Verdict** | Pointer to **string** | Domain Reputation verdict. | [optional] 
**Severity** | Pointer to **string** | Severity of the main threat. | [optional] 
**Confidence** | Pointer to **float32** | Confidence of the verdict, 0 to 1. | [optional] 
**TrustScore** | Pointer to **int32** | 0 to 100; higher is more trustworthy. | [optional] 
**TrustBand** | Pointer to **string** | Band of trust_score. | [optional] 
**IsDga** | Pointer to **bool** | The name looks algorithmically generated. | [optional] 
**DgaScore** | Pointer to **float32** | 0 to 1 DGA likelihood. | [optional] 
**ThreatTypes** | Pointer to **[]string** | Threat categories matched, such as phishing or spam. | [optional] 
**PivotMatches** | Pointer to [**[]SignupFraudDomainReputationPivotMatchesInner**](SignupFraudDomainReputationPivotMatchesInner.md) | Infrastructure shared with known malicious domains. | [optional] 
**RecommendedAction** | Pointer to **string** | Domain Reputation&#39;s own recommendation. | [optional] 
**DeliverabilityScore** | Pointer to **int32** | Email setup score, 0 to 100. | [optional] 
**DeliverabilityGrade** | Pointer to **string** | Grade of deliverability_score. | [optional] 
**DkimFound** | Pointer to **bool** | A DKIM selector was found. | [optional] 
**WhyFlagged** | Pointer to **[]string** | Human-readable reasons from Domain Reputation. | [optional] 

## Methods

### NewSignupFraudDomainReputation

`func NewSignupFraudDomainReputation() *SignupFraudDomainReputation`

NewSignupFraudDomainReputation instantiates a new SignupFraudDomainReputation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSignupFraudDomainReputationWithDefaults

`func NewSignupFraudDomainReputationWithDefaults() *SignupFraudDomainReputation`

NewSignupFraudDomainReputationWithDefaults instantiates a new SignupFraudDomainReputation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVerdict

`func (o *SignupFraudDomainReputation) GetVerdict() string`

GetVerdict returns the Verdict field if non-nil, zero value otherwise.

### GetVerdictOk

`func (o *SignupFraudDomainReputation) GetVerdictOk() (*string, bool)`

GetVerdictOk returns a tuple with the Verdict field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerdict

`func (o *SignupFraudDomainReputation) SetVerdict(v string)`

SetVerdict sets Verdict field to given value.

### HasVerdict

`func (o *SignupFraudDomainReputation) HasVerdict() bool`

HasVerdict returns a boolean if a field has been set.

### GetSeverity

`func (o *SignupFraudDomainReputation) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *SignupFraudDomainReputation) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *SignupFraudDomainReputation) SetSeverity(v string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *SignupFraudDomainReputation) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### GetConfidence

`func (o *SignupFraudDomainReputation) GetConfidence() float32`

GetConfidence returns the Confidence field if non-nil, zero value otherwise.

### GetConfidenceOk

`func (o *SignupFraudDomainReputation) GetConfidenceOk() (*float32, bool)`

GetConfidenceOk returns a tuple with the Confidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidence

`func (o *SignupFraudDomainReputation) SetConfidence(v float32)`

SetConfidence sets Confidence field to given value.

### HasConfidence

`func (o *SignupFraudDomainReputation) HasConfidence() bool`

HasConfidence returns a boolean if a field has been set.

### GetTrustScore

`func (o *SignupFraudDomainReputation) GetTrustScore() int32`

GetTrustScore returns the TrustScore field if non-nil, zero value otherwise.

### GetTrustScoreOk

`func (o *SignupFraudDomainReputation) GetTrustScoreOk() (*int32, bool)`

GetTrustScoreOk returns a tuple with the TrustScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustScore

`func (o *SignupFraudDomainReputation) SetTrustScore(v int32)`

SetTrustScore sets TrustScore field to given value.

### HasTrustScore

`func (o *SignupFraudDomainReputation) HasTrustScore() bool`

HasTrustScore returns a boolean if a field has been set.

### GetTrustBand

`func (o *SignupFraudDomainReputation) GetTrustBand() string`

GetTrustBand returns the TrustBand field if non-nil, zero value otherwise.

### GetTrustBandOk

`func (o *SignupFraudDomainReputation) GetTrustBandOk() (*string, bool)`

GetTrustBandOk returns a tuple with the TrustBand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrustBand

`func (o *SignupFraudDomainReputation) SetTrustBand(v string)`

SetTrustBand sets TrustBand field to given value.

### HasTrustBand

`func (o *SignupFraudDomainReputation) HasTrustBand() bool`

HasTrustBand returns a boolean if a field has been set.

### GetIsDga

`func (o *SignupFraudDomainReputation) GetIsDga() bool`

GetIsDga returns the IsDga field if non-nil, zero value otherwise.

### GetIsDgaOk

`func (o *SignupFraudDomainReputation) GetIsDgaOk() (*bool, bool)`

GetIsDgaOk returns a tuple with the IsDga field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDga

`func (o *SignupFraudDomainReputation) SetIsDga(v bool)`

SetIsDga sets IsDga field to given value.

### HasIsDga

`func (o *SignupFraudDomainReputation) HasIsDga() bool`

HasIsDga returns a boolean if a field has been set.

### GetDgaScore

`func (o *SignupFraudDomainReputation) GetDgaScore() float32`

GetDgaScore returns the DgaScore field if non-nil, zero value otherwise.

### GetDgaScoreOk

`func (o *SignupFraudDomainReputation) GetDgaScoreOk() (*float32, bool)`

GetDgaScoreOk returns a tuple with the DgaScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDgaScore

`func (o *SignupFraudDomainReputation) SetDgaScore(v float32)`

SetDgaScore sets DgaScore field to given value.

### HasDgaScore

`func (o *SignupFraudDomainReputation) HasDgaScore() bool`

HasDgaScore returns a boolean if a field has been set.

### GetThreatTypes

`func (o *SignupFraudDomainReputation) GetThreatTypes() []string`

GetThreatTypes returns the ThreatTypes field if non-nil, zero value otherwise.

### GetThreatTypesOk

`func (o *SignupFraudDomainReputation) GetThreatTypesOk() (*[]string, bool)`

GetThreatTypesOk returns a tuple with the ThreatTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreatTypes

`func (o *SignupFraudDomainReputation) SetThreatTypes(v []string)`

SetThreatTypes sets ThreatTypes field to given value.

### HasThreatTypes

`func (o *SignupFraudDomainReputation) HasThreatTypes() bool`

HasThreatTypes returns a boolean if a field has been set.

### GetPivotMatches

`func (o *SignupFraudDomainReputation) GetPivotMatches() []SignupFraudDomainReputationPivotMatchesInner`

GetPivotMatches returns the PivotMatches field if non-nil, zero value otherwise.

### GetPivotMatchesOk

`func (o *SignupFraudDomainReputation) GetPivotMatchesOk() (*[]SignupFraudDomainReputationPivotMatchesInner, bool)`

GetPivotMatchesOk returns a tuple with the PivotMatches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPivotMatches

`func (o *SignupFraudDomainReputation) SetPivotMatches(v []SignupFraudDomainReputationPivotMatchesInner)`

SetPivotMatches sets PivotMatches field to given value.

### HasPivotMatches

`func (o *SignupFraudDomainReputation) HasPivotMatches() bool`

HasPivotMatches returns a boolean if a field has been set.

### GetRecommendedAction

`func (o *SignupFraudDomainReputation) GetRecommendedAction() string`

GetRecommendedAction returns the RecommendedAction field if non-nil, zero value otherwise.

### GetRecommendedActionOk

`func (o *SignupFraudDomainReputation) GetRecommendedActionOk() (*string, bool)`

GetRecommendedActionOk returns a tuple with the RecommendedAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommendedAction

`func (o *SignupFraudDomainReputation) SetRecommendedAction(v string)`

SetRecommendedAction sets RecommendedAction field to given value.

### HasRecommendedAction

`func (o *SignupFraudDomainReputation) HasRecommendedAction() bool`

HasRecommendedAction returns a boolean if a field has been set.

### GetDeliverabilityScore

`func (o *SignupFraudDomainReputation) GetDeliverabilityScore() int32`

GetDeliverabilityScore returns the DeliverabilityScore field if non-nil, zero value otherwise.

### GetDeliverabilityScoreOk

`func (o *SignupFraudDomainReputation) GetDeliverabilityScoreOk() (*int32, bool)`

GetDeliverabilityScoreOk returns a tuple with the DeliverabilityScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliverabilityScore

`func (o *SignupFraudDomainReputation) SetDeliverabilityScore(v int32)`

SetDeliverabilityScore sets DeliverabilityScore field to given value.

### HasDeliverabilityScore

`func (o *SignupFraudDomainReputation) HasDeliverabilityScore() bool`

HasDeliverabilityScore returns a boolean if a field has been set.

### GetDeliverabilityGrade

`func (o *SignupFraudDomainReputation) GetDeliverabilityGrade() string`

GetDeliverabilityGrade returns the DeliverabilityGrade field if non-nil, zero value otherwise.

### GetDeliverabilityGradeOk

`func (o *SignupFraudDomainReputation) GetDeliverabilityGradeOk() (*string, bool)`

GetDeliverabilityGradeOk returns a tuple with the DeliverabilityGrade field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliverabilityGrade

`func (o *SignupFraudDomainReputation) SetDeliverabilityGrade(v string)`

SetDeliverabilityGrade sets DeliverabilityGrade field to given value.

### HasDeliverabilityGrade

`func (o *SignupFraudDomainReputation) HasDeliverabilityGrade() bool`

HasDeliverabilityGrade returns a boolean if a field has been set.

### GetDkimFound

`func (o *SignupFraudDomainReputation) GetDkimFound() bool`

GetDkimFound returns the DkimFound field if non-nil, zero value otherwise.

### GetDkimFoundOk

`func (o *SignupFraudDomainReputation) GetDkimFoundOk() (*bool, bool)`

GetDkimFoundOk returns a tuple with the DkimFound field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDkimFound

`func (o *SignupFraudDomainReputation) SetDkimFound(v bool)`

SetDkimFound sets DkimFound field to given value.

### HasDkimFound

`func (o *SignupFraudDomainReputation) HasDkimFound() bool`

HasDkimFound returns a boolean if a field has been set.

### GetWhyFlagged

`func (o *SignupFraudDomainReputation) GetWhyFlagged() []string`

GetWhyFlagged returns the WhyFlagged field if non-nil, zero value otherwise.

### GetWhyFlaggedOk

`func (o *SignupFraudDomainReputation) GetWhyFlaggedOk() (*[]string, bool)`

GetWhyFlaggedOk returns a tuple with the WhyFlagged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhyFlagged

`func (o *SignupFraudDomainReputation) SetWhyFlagged(v []string)`

SetWhyFlagged sets WhyFlagged field to given value.

### HasWhyFlagged

`func (o *SignupFraudDomainReputation) HasWhyFlagged() bool`

HasWhyFlagged returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


