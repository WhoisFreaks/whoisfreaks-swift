# SSLAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**sslLookup**](SSLAPI.md#ssllookup) | **GET** /v1.0/ssl/live | SSL Certificate Lookup
[**sslLookupV2**](SSLAPI.md#ssllookupv2) | **GET** /v2.0/ssl/live | SSL certificate lookup (v2.0)


# **sslLookup**
```swift
    open class func sslLookup(domainName: String, chain: Bool? = nil, sslRaw: Bool? = nil, format: Format_sslLookup? = nil, completion: @escaping (_ data: SslResponse?, _ error: Error?) -> Void)
```

SSL Certificate Lookup

Real-time SSL cert with optional chain.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | 
let chain = true // Bool |  (optional) (default to false)
let sslRaw = true // Bool |  (optional) (default to false)
let format = "format_example" // String |  (optional) (default to .json)

// SSL Certificate Lookup
SSLAPI.sslLookup(domainName: domainName, chain: chain, sslRaw: sslRaw, format: format) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **String** |  | 
 **chain** | **Bool** |  | [optional] [default to false]
 **sslRaw** | **Bool** |  | [optional] [default to false]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**SslResponse**](SslResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sslLookupV2**
```swift
    open class func sslLookupV2(domainName: String, chain: Bool? = nil, sslRaw: Bool? = nil, format: Format_sslLookupV2? = nil, completion: @escaping (_ data: SslResponseV2?, _ error: Error?) -> Void)
```

SSL certificate lookup (v2.0)

Real-time SSL certificates for a domain, fetched both with SNI and without SNI from the domain's IP address. 1 credit per certificate returned, or 0.5 per certificate with chain=true.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | Domain to fetch the certificates for
let chain = true // Bool | Set true to include the full certificate chain, up to the root. (optional) (default to false)
let sslRaw = true // Bool | Set true to include the raw PEM text of the certificates. (optional) (default to false)
let format = "format_example" // String |  (optional) (default to .json)

// SSL certificate lookup (v2.0)
SSLAPI.sslLookupV2(domainName: domainName, chain: chain, sslRaw: sslRaw, format: format) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domainName** | **String** | Domain to fetch the certificates for | 
 **chain** | **Bool** | Set true to include the full certificate chain, up to the root. | [optional] [default to false]
 **sslRaw** | **Bool** | Set true to include the raw PEM text of the certificates. | [optional] [default to false]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**SslResponseV2**](SslResponseV2.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

