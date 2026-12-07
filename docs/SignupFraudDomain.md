# SignupFraudDomain

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The email&#39;s domain. | [optional] 
**isTrustedProvider** | **Bool** | Well-established email provider. | [optional] 
**isKnownAbusive** | **Bool** | Known disposable or abusive email provider (a hard block). | [optional] 
**registered** | **Bool** | The domain is registered. | [optional] 
**createdDate** | **OpenAPIDateWithoutTime** | Registration date. | [optional] 
**updatedDate** | **OpenAPIDateWithoutTime** | Last update of the registration. | [optional] 
**expiryDate** | **OpenAPIDateWithoutTime** | Expiry date. | [optional] 
**ageDays** | **Int** | Days since registration. | [optional] 
**registrar** | **String** | Registrar name. | [optional] 
**privacyWhois** | **Bool** | The registrant is hidden or redacted. | [optional] 
**mxRecords** | **[String]** | The domain&#39;s mail servers. | [optional] 
**mxProvider** | **String** | Mail provider recognised from the MX records, such as google, microsoft, zoho, proofpoint. | [optional] 
**hasNullMx** | **Bool** | The domain publishes a null MX and accepts no email (a hard block). | [optional] 
**disposableMxHost** | **String** | The mail server shared with known disposable services, when one is found. | [optional] 
**hasSpf** | **Bool** | The domain publishes an SPF record. | [optional] 
**hasDmarc** | **Bool** | The domain publishes a DMARC record. | [optional] 
**dmarcPolicy** | **String** | The DMARC policy, when DMARC exists. | [optional] 
**isRiskyTld** | **Bool** | The TLD is frequently abused. | [optional] 
**isSpamListed** | **Bool** | The domain is listed in spam databases. | [optional] 
**reputation** | [**SignupFraudDomainReputation**](SignupFraudDomainReputation.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


