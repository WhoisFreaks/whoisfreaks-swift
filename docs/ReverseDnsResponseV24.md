# ReverseDnsResponseV24

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**totalRecords** | **Int** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. | [optional] 
**totalRecordsCapped** | **Bool** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 onwards. | [optional] 
**totalPages** | **Int** |  | [optional] 
**currentPage** | **Int** |  | [optional] 
**reverseDnsRecords** | [DnsEntryV24] |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


