# SignupFraudIp

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **String** | The IP as sent. | [optional] 
**isPublic** | **Bool** | false for private or reserved IPs; then no IP lookup is made and private_ip is added. | [optional] 
**countryCode** | **String** | ISO 3166-1 alpha-2 country of the IP. | [optional] 
**countryName** | **String** | Country name. | [optional] 
**asn** | **String** | Autonomous system number. | [optional] 
**asOrganization** | **String** | Organization that owns the AS. | [optional] 
**asType** | **String** | Type of network, as reported by the IP Reputation API. | [optional] 
**threatScore** | **Int** | 0 to 100; 50 or more adds elevated_threat_ip, 75 or more high_threat_ip. | [optional] 
**isVpn** | **Bool** | VPN service. | [optional] 
**isProxy** | **Bool** | Proxy. | [optional] 
**isResidentialProxy** | **Bool** | Residential proxy network. | [optional] 
**isTor** | **Bool** | Tor exit node. | [optional] 
**isRelay** | **Bool** | Privacy relay egress, such as iCloud Private Relay. | [optional] 
**isAnonymous** | **Bool** | Any anonymizer (VPN, proxy, Tor or relay). | [optional] 
**isKnownAttacker** | **Bool** | Known source of attacks. | [optional] 
**isBot** | **Bool** | Bot activity seen from this IP. | [optional] 
**isKnownGoodBot** | **Bool** | A known good bot, such as a search engine crawler. | [optional] 
**isSpam** | **Bool** | Associated with spam. | [optional] 
**isCloudProvider** | **Bool** | Cloud or hosting provider. | [optional] 
**cloudProvider** | **String** | Name of the cloud provider, when known. | [optional] 
**isCorporateGateway** | **Bool** | Corporate secure web gateway (Zscaler, Netskope...); lowers the score. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


