# SignupFraudDomainReputation

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verdict** | **String** | Domain Reputation verdict. | [optional] 
**severity** | **String** | Severity of the main threat. | [optional] 
**confidence** | **Double** | Confidence of the verdict, 0 to 1. | [optional] 
**trustScore** | **Int** | 0 to 100; higher is more trustworthy. | [optional] 
**trustBand** | **String** | Band of trust_score. | [optional] 
**isDga** | **Bool** | The name looks algorithmically generated. | [optional] 
**dgaScore** | **Double** | 0 to 1 DGA likelihood. | [optional] 
**threatTypes** | **[String]** | Threat categories matched, such as phishing or spam. | [optional] 
**pivotMatches** | [SignupFraudDomainReputationPivotMatchesInner] | Infrastructure shared with known malicious domains. | [optional] 
**recommendedAction** | **String** | Domain Reputation&#39;s own recommendation. | [optional] 
**deliverabilityScore** | **Int** | Email setup score, 0 to 100. | [optional] 
**deliverabilityGrade** | **String** | Grade of deliverability_score. | [optional] 
**dkimFound** | **Bool** | A DKIM selector was found. | [optional] 
**whyFlagged** | **[String]** | Human-readable reasons from Domain Reputation. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


