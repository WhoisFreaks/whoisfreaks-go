# SslResponseV2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | Pointer to **string** |  | [optional] 
**QueryTime** | Pointer to **string** | yyyy-MM-dd HH:mm:ss | [optional] 
**IpAddress** | Pointer to **string** | IP address the non-SNI certificates were fetched from | [optional] 
**SniSslCertificates** | Pointer to [**[]SslCertificate**](SslCertificate.md) |  | [optional] 
**NonSniSslCertificates** | Pointer to [**[]SslCertificate**](SslCertificate.md) |  | [optional] 
**SniSslRaw** | Pointer to **string** | Raw PEM of the SNI certificates, with sslRaw&#x3D;true | [optional] 
**NonSniSslRaw** | Pointer to **string** | Raw PEM of the non-SNI certificates, with sslRaw&#x3D;true | [optional] 

## Methods

### NewSslResponseV2

`func NewSslResponseV2() *SslResponseV2`

NewSslResponseV2 instantiates a new SslResponseV2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSslResponseV2WithDefaults

`func NewSslResponseV2WithDefaults() *SslResponseV2`

NewSslResponseV2WithDefaults instantiates a new SslResponseV2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomainName

`func (o *SslResponseV2) GetDomainName() string`

GetDomainName returns the DomainName field if non-nil, zero value otherwise.

### GetDomainNameOk

`func (o *SslResponseV2) GetDomainNameOk() (*string, bool)`

GetDomainNameOk returns a tuple with the DomainName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainName

`func (o *SslResponseV2) SetDomainName(v string)`

SetDomainName sets DomainName field to given value.

### HasDomainName

`func (o *SslResponseV2) HasDomainName() bool`

HasDomainName returns a boolean if a field has been set.

### GetQueryTime

`func (o *SslResponseV2) GetQueryTime() string`

GetQueryTime returns the QueryTime field if non-nil, zero value otherwise.

### GetQueryTimeOk

`func (o *SslResponseV2) GetQueryTimeOk() (*string, bool)`

GetQueryTimeOk returns a tuple with the QueryTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueryTime

`func (o *SslResponseV2) SetQueryTime(v string)`

SetQueryTime sets QueryTime field to given value.

### HasQueryTime

`func (o *SslResponseV2) HasQueryTime() bool`

HasQueryTime returns a boolean if a field has been set.

### GetIpAddress

`func (o *SslResponseV2) GetIpAddress() string`

GetIpAddress returns the IpAddress field if non-nil, zero value otherwise.

### GetIpAddressOk

`func (o *SslResponseV2) GetIpAddressOk() (*string, bool)`

GetIpAddressOk returns a tuple with the IpAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpAddress

`func (o *SslResponseV2) SetIpAddress(v string)`

SetIpAddress sets IpAddress field to given value.

### HasIpAddress

`func (o *SslResponseV2) HasIpAddress() bool`

HasIpAddress returns a boolean if a field has been set.

### GetSniSslCertificates

`func (o *SslResponseV2) GetSniSslCertificates() []SslCertificate`

GetSniSslCertificates returns the SniSslCertificates field if non-nil, zero value otherwise.

### GetSniSslCertificatesOk

`func (o *SslResponseV2) GetSniSslCertificatesOk() (*[]SslCertificate, bool)`

GetSniSslCertificatesOk returns a tuple with the SniSslCertificates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSniSslCertificates

`func (o *SslResponseV2) SetSniSslCertificates(v []SslCertificate)`

SetSniSslCertificates sets SniSslCertificates field to given value.

### HasSniSslCertificates

`func (o *SslResponseV2) HasSniSslCertificates() bool`

HasSniSslCertificates returns a boolean if a field has been set.

### GetNonSniSslCertificates

`func (o *SslResponseV2) GetNonSniSslCertificates() []SslCertificate`

GetNonSniSslCertificates returns the NonSniSslCertificates field if non-nil, zero value otherwise.

### GetNonSniSslCertificatesOk

`func (o *SslResponseV2) GetNonSniSslCertificatesOk() (*[]SslCertificate, bool)`

GetNonSniSslCertificatesOk returns a tuple with the NonSniSslCertificates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonSniSslCertificates

`func (o *SslResponseV2) SetNonSniSslCertificates(v []SslCertificate)`

SetNonSniSslCertificates sets NonSniSslCertificates field to given value.

### HasNonSniSslCertificates

`func (o *SslResponseV2) HasNonSniSslCertificates() bool`

HasNonSniSslCertificates returns a boolean if a field has been set.

### GetSniSslRaw

`func (o *SslResponseV2) GetSniSslRaw() string`

GetSniSslRaw returns the SniSslRaw field if non-nil, zero value otherwise.

### GetSniSslRawOk

`func (o *SslResponseV2) GetSniSslRawOk() (*string, bool)`

GetSniSslRawOk returns a tuple with the SniSslRaw field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSniSslRaw

`func (o *SslResponseV2) SetSniSslRaw(v string)`

SetSniSslRaw sets SniSslRaw field to given value.

### HasSniSslRaw

`func (o *SslResponseV2) HasSniSslRaw() bool`

HasSniSslRaw returns a boolean if a field has been set.

### GetNonSniSslRaw

`func (o *SslResponseV2) GetNonSniSslRaw() string`

GetNonSniSslRaw returns the NonSniSslRaw field if non-nil, zero value otherwise.

### GetNonSniSslRawOk

`func (o *SslResponseV2) GetNonSniSslRawOk() (*string, bool)`

GetNonSniSslRawOk returns a tuple with the NonSniSslRaw field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNonSniSslRaw

`func (o *SslResponseV2) SetNonSniSslRaw(v string)`

SetNonSniSslRaw sets NonSniSslRaw field to given value.

### HasNonSniSslRaw

`func (o *SslResponseV2) HasNonSniSslRaw() bool`

HasNonSniSslRaw returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


