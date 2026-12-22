# DomainAvailabilityResponseV3

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **String** |  | [optional] 
**availability** | **String** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] 
**lifecycleStage** | **String** | UNAVAILABLE domains only: registered, expired, redemption, pending_delete or restricted. See DomainAvailabilityItemV3. | [optional] 
**expiryDate** | **String** | UNAVAILABLE domains only. The expiry date from the live WHOIS record. | [optional] 
**domainStatus** | **[String]** | UNAVAILABLE domains only. The record&#39;s status codes, in lower case. | [optional] 
**message** | **String** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] 
**domainAvailableResponse** | [DomainAvailabilityItemV3] | Returned instead of domain and availability when sug&#x3D;true. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


