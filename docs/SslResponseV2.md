# SslResponseV2

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domainName** | **String** |  | [optional] 
**queryTime** | **String** | yyyy-MM-dd HH:mm:ss | [optional] 
**ipAddress** | **String** | IP address the non-SNI certificates were fetched from | [optional] 
**sniSslCertificates** | [SslCertificate] |  | [optional] 
**nonSniSslCertificates** | [SslCertificate] |  | [optional] 
**sniSslRaw** | **String** | Raw PEM of the SNI certificates, with sslRaw&#x3D;true | [optional] 
**nonSniSslRaw** | **String** | Raw PEM of the non-SNI certificates, with sslRaw&#x3D;true | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


