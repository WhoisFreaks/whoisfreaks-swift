# SignupFraudResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requestId** | **String** | ID of this check. Quote it when you contact support about a result. | [optional] 
**verdict** | **String** | The decision for this signup. allow: let it through. review: add a step (email verification, CAPTCHA, phone check, or hold free credits). block: refuse it, or create the account without trial credits. | [optional] 
**riskScore** | **Int** | Sum of the weights of the reasons that fired, capped to 0 to 100. Hard-block reasons set it to 100. | [optional] 
**riskLevel** | **String** | low (0 to 39), medium (40 to 69) or high (70 to 100). | [optional] 
**reasons** | [SignupFraudReason] | Every signal that fired, hard blocks first, then by weight. Empty when nothing fired. | [optional] 
**email** | [**SignupFraudEmail**](SignupFraudEmail.md) |  | [optional] 
**domain** | [**SignupFraudDomain**](SignupFraudDomain.md) |  | [optional] 
**ip** | [**SignupFraudIp**](SignupFraudIp.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


