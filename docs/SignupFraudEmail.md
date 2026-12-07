# SignupFraudEmail

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **String** | The address as sent. | [optional] 
**normalized** | **String** | The address with +tags removed (and dots removed for Gmail). | [optional] 
**isFreeProvider** | **Bool** | The domain is a free mail provider such as Gmail or Outlook. | [optional] 
**isDisposable** | **Bool** | The domain is a disposable or temporary email service. | [optional] 
**isRole** | **Bool** | Role or shared address (admin@, info@, support@...). | [optional] 
**isSubaddressed** | **Bool** | The address uses a +tag. | [optional] 
**isRelay** | **Bool** | Privacy relay or alias, such as Apple Hide My Email. | [optional] 
**usernameRandomScore** | **Double** | 0 to 1, how machine-generated the username looks. Higher is more random. | [optional] 
**didYouMean** | **String** | The likely intended address when the domain looks like a typo of a popular mail domain. Present only then. | [optional] 
**deliverability** | **String** | Result of the mailbox check. Present only when the mailbox was checked. | [optional] 
**isCatchAll** | **Bool** | The domain accepts mail for any address. Mailbox check only. | [optional] 
**isMailboxFull** | **Bool** | The mailbox is full, often a sign it is abandoned. Mailbox check only. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


