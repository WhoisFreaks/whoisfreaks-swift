# IPReputationAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulkIpReputation**](IPReputationAPI.md#bulkipreputation) | **POST** /v1.0/security | Bulk IP Reputation
[**bulkIpReputationV2**](IPReputationAPI.md#bulkipreputationv2) | **POST** /v2.0/security | Bulk IP Reputation (v2.0)
[**ipReputation**](IPReputationAPI.md#ipreputation) | **GET** /v1.0/security | IP Reputation Lookup
[**ipReputationV2**](IPReputationAPI.md#ipreputationv2) | **GET** /v2.0/security | IP Reputation Lookup (v2.0)


# **bulkIpReputation**
```swift
    open class func bulkIpReputation(bulkGeolocationRequest: BulkGeolocationRequest, completion: @escaping (_ data: [IpReputationResponse]?, _ error: Error?) -> Void)
```

Bulk IP Reputation

Up to 100 IPs.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let bulkGeolocationRequest = bulkGeolocation_request(ips: ["ips_example"]) // BulkGeolocationRequest | 

// Bulk IP Reputation
IPReputationAPI.bulkIpReputation(bulkGeolocationRequest: bulkGeolocationRequest) { (response, error) in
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
 **bulkGeolocationRequest** | [**BulkGeolocationRequest**](BulkGeolocationRequest.md) |  | 

### Return type

[**[IpReputationResponse]**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulkIpReputationV2**
```swift
    open class func bulkIpReputationV2(bulkIpReputationV2Request: BulkIpReputationV2Request, completion: @escaping (_ data: [IpReputationResponse]?, _ error: Error?) -> Void)
```

Bulk IP Reputation (v2.0)

Up to 100 IPs, returning the same entry as GET /v2.0/security for each one. An invalid IP returns an error object for that entry only; the rest are still returned. 1 credit per IP.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let bulkIpReputationV2Request = bulkIpReputationV2_request(ips: ["ips_example"]) // BulkIpReputationV2Request | 

// Bulk IP Reputation (v2.0)
IPReputationAPI.bulkIpReputationV2(bulkIpReputationV2Request: bulkIpReputationV2Request) { (response, error) in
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
 **bulkIpReputationV2Request** | [**BulkIpReputationV2Request**](BulkIpReputationV2Request.md) |  | 

### Return type

[**[IpReputationResponse]**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ipReputation**
```swift
    open class func ipReputation(ip: String, completion: @escaping (_ data: IpReputationResponse?, _ error: Error?) -> Void)
```

IP Reputation Lookup

Threat intel for IP: VPN, proxy, Tor, bots. 1 credit.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let ip = "ip_example" // String | 

// IP Reputation Lookup
IPReputationAPI.ipReputation(ip: ip) { (response, error) in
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
 **ip** | **String** |  | 

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ipReputationV2**
```swift
    open class func ipReputationV2(ip: String, completion: @escaping (_ data: IpReputationResponse?, _ error: Error?) -> Void)
```

IP Reputation Lookup (v2.0)

Same lookup as /v1.0/security on a restructured response. The ASN block moves to the top level as asn, network gains the announced route prefix with the anycast and CDN flags, and the security block uses the newer field names with the added VPN, relay, residential proxy, bot and corporate gateway signals. Note that asn_name, allocation_status, num_of_ipv4_routes, num_of_ipv6_routes and network.company are only in v1.0. 1 credit.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let ip = "ip_example" // String | IP address to look up.

// IP Reputation Lookup (v2.0)
IPReputationAPI.ipReputationV2(ip: ip) { (response, error) in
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
 **ip** | **String** | IP address to look up. | 

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

