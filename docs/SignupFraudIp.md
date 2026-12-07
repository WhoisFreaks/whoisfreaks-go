# SignupFraudIp

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | Pointer to **string** | The IP as sent. | [optional] 
**IsPublic** | Pointer to **bool** | false for private or reserved IPs; then no IP lookup is made and private_ip is added. | [optional] 
**CountryCode** | Pointer to **string** | ISO 3166-1 alpha-2 country of the IP. | [optional] 
**CountryName** | Pointer to **string** | Country name. | [optional] 
**Asn** | Pointer to **string** | Autonomous system number. | [optional] 
**AsOrganization** | Pointer to **string** | Organization that owns the AS. | [optional] 
**AsType** | Pointer to **string** | Type of network, as reported by the IP Reputation API. | [optional] 
**ThreatScore** | Pointer to **int32** | 0 to 100; 50 or more adds elevated_threat_ip, 75 or more high_threat_ip. | [optional] 
**IsVpn** | Pointer to **bool** | VPN service. | [optional] 
**IsProxy** | Pointer to **bool** | Proxy. | [optional] 
**IsResidentialProxy** | Pointer to **bool** | Residential proxy network. | [optional] 
**IsTor** | Pointer to **bool** | Tor exit node. | [optional] 
**IsRelay** | Pointer to **bool** | Privacy relay egress, such as iCloud Private Relay. | [optional] 
**IsAnonymous** | Pointer to **bool** | Any anonymizer (VPN, proxy, Tor or relay). | [optional] 
**IsKnownAttacker** | Pointer to **bool** | Known source of attacks. | [optional] 
**IsBot** | Pointer to **bool** | Bot activity seen from this IP. | [optional] 
**IsKnownGoodBot** | Pointer to **bool** | A known good bot, such as a search engine crawler. | [optional] 
**IsSpam** | Pointer to **bool** | Associated with spam. | [optional] 
**IsCloudProvider** | Pointer to **bool** | Cloud or hosting provider. | [optional] 
**CloudProvider** | Pointer to **string** | Name of the cloud provider, when known. | [optional] 
**IsCorporateGateway** | Pointer to **bool** | Corporate secure web gateway (Zscaler, Netskope...); lowers the score. | [optional] 

## Methods

### NewSignupFraudIp

`func NewSignupFraudIp() *SignupFraudIp`

NewSignupFraudIp instantiates a new SignupFraudIp object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSignupFraudIpWithDefaults

`func NewSignupFraudIpWithDefaults() *SignupFraudIp`

NewSignupFraudIpWithDefaults instantiates a new SignupFraudIp object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddress

`func (o *SignupFraudIp) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *SignupFraudIp) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *SignupFraudIp) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *SignupFraudIp) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### GetIsPublic

`func (o *SignupFraudIp) GetIsPublic() bool`

GetIsPublic returns the IsPublic field if non-nil, zero value otherwise.

### GetIsPublicOk

`func (o *SignupFraudIp) GetIsPublicOk() (*bool, bool)`

GetIsPublicOk returns a tuple with the IsPublic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsPublic

`func (o *SignupFraudIp) SetIsPublic(v bool)`

SetIsPublic sets IsPublic field to given value.

### HasIsPublic

`func (o *SignupFraudIp) HasIsPublic() bool`

HasIsPublic returns a boolean if a field has been set.

### GetCountryCode

`func (o *SignupFraudIp) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *SignupFraudIp) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *SignupFraudIp) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.

### HasCountryCode

`func (o *SignupFraudIp) HasCountryCode() bool`

HasCountryCode returns a boolean if a field has been set.

### GetCountryName

`func (o *SignupFraudIp) GetCountryName() string`

GetCountryName returns the CountryName field if non-nil, zero value otherwise.

### GetCountryNameOk

`func (o *SignupFraudIp) GetCountryNameOk() (*string, bool)`

GetCountryNameOk returns a tuple with the CountryName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryName

`func (o *SignupFraudIp) SetCountryName(v string)`

SetCountryName sets CountryName field to given value.

### HasCountryName

`func (o *SignupFraudIp) HasCountryName() bool`

HasCountryName returns a boolean if a field has been set.

### GetAsn

`func (o *SignupFraudIp) GetAsn() string`

GetAsn returns the Asn field if non-nil, zero value otherwise.

### GetAsnOk

`func (o *SignupFraudIp) GetAsnOk() (*string, bool)`

GetAsnOk returns a tuple with the Asn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAsn

`func (o *SignupFraudIp) SetAsn(v string)`

SetAsn sets Asn field to given value.

### HasAsn

`func (o *SignupFraudIp) HasAsn() bool`

HasAsn returns a boolean if a field has been set.

### GetAsOrganization

`func (o *SignupFraudIp) GetAsOrganization() string`

GetAsOrganization returns the AsOrganization field if non-nil, zero value otherwise.

### GetAsOrganizationOk

`func (o *SignupFraudIp) GetAsOrganizationOk() (*string, bool)`

GetAsOrganizationOk returns a tuple with the AsOrganization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAsOrganization

`func (o *SignupFraudIp) SetAsOrganization(v string)`

SetAsOrganization sets AsOrganization field to given value.

### HasAsOrganization

`func (o *SignupFraudIp) HasAsOrganization() bool`

HasAsOrganization returns a boolean if a field has been set.

### GetAsType

`func (o *SignupFraudIp) GetAsType() string`

GetAsType returns the AsType field if non-nil, zero value otherwise.

### GetAsTypeOk

`func (o *SignupFraudIp) GetAsTypeOk() (*string, bool)`

GetAsTypeOk returns a tuple with the AsType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAsType

`func (o *SignupFraudIp) SetAsType(v string)`

SetAsType sets AsType field to given value.

### HasAsType

`func (o *SignupFraudIp) HasAsType() bool`

HasAsType returns a boolean if a field has been set.

### GetThreatScore

`func (o *SignupFraudIp) GetThreatScore() int32`

GetThreatScore returns the ThreatScore field if non-nil, zero value otherwise.

### GetThreatScoreOk

`func (o *SignupFraudIp) GetThreatScoreOk() (*int32, bool)`

GetThreatScoreOk returns a tuple with the ThreatScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreatScore

`func (o *SignupFraudIp) SetThreatScore(v int32)`

SetThreatScore sets ThreatScore field to given value.

### HasThreatScore

`func (o *SignupFraudIp) HasThreatScore() bool`

HasThreatScore returns a boolean if a field has been set.

### GetIsVpn

`func (o *SignupFraudIp) GetIsVpn() bool`

GetIsVpn returns the IsVpn field if non-nil, zero value otherwise.

### GetIsVpnOk

`func (o *SignupFraudIp) GetIsVpnOk() (*bool, bool)`

GetIsVpnOk returns a tuple with the IsVpn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsVpn

`func (o *SignupFraudIp) SetIsVpn(v bool)`

SetIsVpn sets IsVpn field to given value.

### HasIsVpn

`func (o *SignupFraudIp) HasIsVpn() bool`

HasIsVpn returns a boolean if a field has been set.

### GetIsProxy

`func (o *SignupFraudIp) GetIsProxy() bool`

GetIsProxy returns the IsProxy field if non-nil, zero value otherwise.

### GetIsProxyOk

`func (o *SignupFraudIp) GetIsProxyOk() (*bool, bool)`

GetIsProxyOk returns a tuple with the IsProxy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsProxy

`func (o *SignupFraudIp) SetIsProxy(v bool)`

SetIsProxy sets IsProxy field to given value.

### HasIsProxy

`func (o *SignupFraudIp) HasIsProxy() bool`

HasIsProxy returns a boolean if a field has been set.

### GetIsResidentialProxy

`func (o *SignupFraudIp) GetIsResidentialProxy() bool`

GetIsResidentialProxy returns the IsResidentialProxy field if non-nil, zero value otherwise.

### GetIsResidentialProxyOk

`func (o *SignupFraudIp) GetIsResidentialProxyOk() (*bool, bool)`

GetIsResidentialProxyOk returns a tuple with the IsResidentialProxy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsResidentialProxy

`func (o *SignupFraudIp) SetIsResidentialProxy(v bool)`

SetIsResidentialProxy sets IsResidentialProxy field to given value.

### HasIsResidentialProxy

`func (o *SignupFraudIp) HasIsResidentialProxy() bool`

HasIsResidentialProxy returns a boolean if a field has been set.

### GetIsTor

`func (o *SignupFraudIp) GetIsTor() bool`

GetIsTor returns the IsTor field if non-nil, zero value otherwise.

### GetIsTorOk

`func (o *SignupFraudIp) GetIsTorOk() (*bool, bool)`

GetIsTorOk returns a tuple with the IsTor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsTor

`func (o *SignupFraudIp) SetIsTor(v bool)`

SetIsTor sets IsTor field to given value.

### HasIsTor

`func (o *SignupFraudIp) HasIsTor() bool`

HasIsTor returns a boolean if a field has been set.

### GetIsRelay

`func (o *SignupFraudIp) GetIsRelay() bool`

GetIsRelay returns the IsRelay field if non-nil, zero value otherwise.

### GetIsRelayOk

`func (o *SignupFraudIp) GetIsRelayOk() (*bool, bool)`

GetIsRelayOk returns a tuple with the IsRelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRelay

`func (o *SignupFraudIp) SetIsRelay(v bool)`

SetIsRelay sets IsRelay field to given value.

### HasIsRelay

`func (o *SignupFraudIp) HasIsRelay() bool`

HasIsRelay returns a boolean if a field has been set.

### GetIsAnonymous

`func (o *SignupFraudIp) GetIsAnonymous() bool`

GetIsAnonymous returns the IsAnonymous field if non-nil, zero value otherwise.

### GetIsAnonymousOk

`func (o *SignupFraudIp) GetIsAnonymousOk() (*bool, bool)`

GetIsAnonymousOk returns a tuple with the IsAnonymous field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAnonymous

`func (o *SignupFraudIp) SetIsAnonymous(v bool)`

SetIsAnonymous sets IsAnonymous field to given value.

### HasIsAnonymous

`func (o *SignupFraudIp) HasIsAnonymous() bool`

HasIsAnonymous returns a boolean if a field has been set.

### GetIsKnownAttacker

`func (o *SignupFraudIp) GetIsKnownAttacker() bool`

GetIsKnownAttacker returns the IsKnownAttacker field if non-nil, zero value otherwise.

### GetIsKnownAttackerOk

`func (o *SignupFraudIp) GetIsKnownAttackerOk() (*bool, bool)`

GetIsKnownAttackerOk returns a tuple with the IsKnownAttacker field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsKnownAttacker

`func (o *SignupFraudIp) SetIsKnownAttacker(v bool)`

SetIsKnownAttacker sets IsKnownAttacker field to given value.

### HasIsKnownAttacker

`func (o *SignupFraudIp) HasIsKnownAttacker() bool`

HasIsKnownAttacker returns a boolean if a field has been set.

### GetIsBot

`func (o *SignupFraudIp) GetIsBot() bool`

GetIsBot returns the IsBot field if non-nil, zero value otherwise.

### GetIsBotOk

`func (o *SignupFraudIp) GetIsBotOk() (*bool, bool)`

GetIsBotOk returns a tuple with the IsBot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsBot

`func (o *SignupFraudIp) SetIsBot(v bool)`

SetIsBot sets IsBot field to given value.

### HasIsBot

`func (o *SignupFraudIp) HasIsBot() bool`

HasIsBot returns a boolean if a field has been set.

### GetIsKnownGoodBot

`func (o *SignupFraudIp) GetIsKnownGoodBot() bool`

GetIsKnownGoodBot returns the IsKnownGoodBot field if non-nil, zero value otherwise.

### GetIsKnownGoodBotOk

`func (o *SignupFraudIp) GetIsKnownGoodBotOk() (*bool, bool)`

GetIsKnownGoodBotOk returns a tuple with the IsKnownGoodBot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsKnownGoodBot

`func (o *SignupFraudIp) SetIsKnownGoodBot(v bool)`

SetIsKnownGoodBot sets IsKnownGoodBot field to given value.

### HasIsKnownGoodBot

`func (o *SignupFraudIp) HasIsKnownGoodBot() bool`

HasIsKnownGoodBot returns a boolean if a field has been set.

### GetIsSpam

`func (o *SignupFraudIp) GetIsSpam() bool`

GetIsSpam returns the IsSpam field if non-nil, zero value otherwise.

### GetIsSpamOk

`func (o *SignupFraudIp) GetIsSpamOk() (*bool, bool)`

GetIsSpamOk returns a tuple with the IsSpam field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSpam

`func (o *SignupFraudIp) SetIsSpam(v bool)`

SetIsSpam sets IsSpam field to given value.

### HasIsSpam

`func (o *SignupFraudIp) HasIsSpam() bool`

HasIsSpam returns a boolean if a field has been set.

### GetIsCloudProvider

`func (o *SignupFraudIp) GetIsCloudProvider() bool`

GetIsCloudProvider returns the IsCloudProvider field if non-nil, zero value otherwise.

### GetIsCloudProviderOk

`func (o *SignupFraudIp) GetIsCloudProviderOk() (*bool, bool)`

GetIsCloudProviderOk returns a tuple with the IsCloudProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCloudProvider

`func (o *SignupFraudIp) SetIsCloudProvider(v bool)`

SetIsCloudProvider sets IsCloudProvider field to given value.

### HasIsCloudProvider

`func (o *SignupFraudIp) HasIsCloudProvider() bool`

HasIsCloudProvider returns a boolean if a field has been set.

### GetCloudProvider

`func (o *SignupFraudIp) GetCloudProvider() string`

GetCloudProvider returns the CloudProvider field if non-nil, zero value otherwise.

### GetCloudProviderOk

`func (o *SignupFraudIp) GetCloudProviderOk() (*string, bool)`

GetCloudProviderOk returns a tuple with the CloudProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProvider

`func (o *SignupFraudIp) SetCloudProvider(v string)`

SetCloudProvider sets CloudProvider field to given value.

### HasCloudProvider

`func (o *SignupFraudIp) HasCloudProvider() bool`

HasCloudProvider returns a boolean if a field has been set.

### GetIsCorporateGateway

`func (o *SignupFraudIp) GetIsCorporateGateway() bool`

GetIsCorporateGateway returns the IsCorporateGateway field if non-nil, zero value otherwise.

### GetIsCorporateGatewayOk

`func (o *SignupFraudIp) GetIsCorporateGatewayOk() (*bool, bool)`

GetIsCorporateGatewayOk returns a tuple with the IsCorporateGateway field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsCorporateGateway

`func (o *SignupFraudIp) SetIsCorporateGateway(v bool)`

SetIsCorporateGateway sets IsCorporateGateway field to given value.

### HasIsCorporateGateway

`func (o *SignupFraudIp) HasIsCorporateGateway() bool`

HasIsCorporateGateway returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


