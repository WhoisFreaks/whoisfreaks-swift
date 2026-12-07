# WHOISAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulkWhois**](WHOISAPI.md#bulkwhois) | **POST** /v2.0/bulkwhois/live | Bulk WHOIS Lookup
[**whoisHistory**](WHOISAPI.md#whoishistory) | **GET** /v2.0/whois/history | Historical WHOIS records for a domain
[**whoisLive**](WHOISAPI.md#whoislive) | **GET** /v2.0/whois/live | Live WHOIS Lookup
[**whoisReverse**](WHOISAPI.md#whoisreverse) | **GET** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword, email, owner or company


# **bulkWhois**
```swift
    open class func bulkWhois(bulkWhoisRequest: BulkWhoisRequest, format: Format_bulkWhois? = nil, completion: @escaping (_ data: BulkWhoisResponse?, _ error: Error?) -> Void)
```

Bulk WHOIS Lookup

Up to 100 domains in one request. 1 credit per successful domain.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let bulkWhoisRequest = bulkWhois_request(domainNames: ["domainNames_example"]) // BulkWhoisRequest | 
let format = "format_example" // String |  (optional) (default to .json)

// Bulk WHOIS Lookup
WHOISAPI.bulkWhois(bulkWhoisRequest: bulkWhoisRequest, format: format) { (response, error) in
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
 **bulkWhoisRequest** | [**BulkWhoisRequest**](BulkWhoisRequest.md) |  | 
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**BulkWhoisResponse**](BulkWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whoisHistory**
```swift
    open class func whoisHistory(domainName: String, format: Format_whoisHistory? = nil, completion: @escaping (_ data: WhoisHistoricalResponse?, _ error: Error?) -> Void)
```

Historical WHOIS records for a domain

Every WHOIS record captured for the domain since 1986, in one response (no pagination). Cost 2 credits.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | Domain to fetch historical WHOIS records for
let format = "format_example" // String |  (optional)

// Historical WHOIS records for a domain
WHOISAPI.whoisHistory(domainName: domainName, format: format) { (response, error) in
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
 **domainName** | **String** | Domain to fetch historical WHOIS records for | 
 **format** | **String** |  | [optional] 

### Return type

[**WhoisHistoricalResponse**](WhoisHistoricalResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whoisLive**
```swift
    open class func whoisLive(domainName: String, format: Format_whoisLive? = nil, completion: @escaping (_ data: WhoisResponse?, _ error: Error?) -> Void)
```

Live WHOIS Lookup

Real-time WHOIS lookup from authoritative servers. Cost 1 credit.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | 
let format = "format_example" // String |  (optional) (default to .json)

// Live WHOIS Lookup
WHOISAPI.whoisLive(domainName: domainName, format: format) { (response, error) in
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
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**WhoisResponse**](WhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **whoisReverse**
```swift
    open class func whoisReverse(keyword: String? = nil, page: Int? = nil, format: Format_whoisReverse? = nil, email: String? = nil, owner: String? = nil, company: String? = nil, mode: Mode_whoisReverse? = nil, exact: Bool? = nil, completion: @escaping (_ data: ReverseWhoisResponse?, _ error: Error?) -> Void)
```

Reverse WHOIS lookup by keyword, email, owner or company

Find every domain whose WHOIS record carries a keyword, email, owner name or company. Pass exactly one of keyword, email, owner or company. Results are paginated 100 domains per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let keyword = "keyword_example" // String | Domain keyword to search for. Matches every domain that contains it unless exact is true. (optional)
let page = 987 // Int | Page number (optional)
let format = "format_example" // String |  (optional)
let email = "email_example" // String | Email address in the WHOIS record, matched exactly or as a regex. (optional)
let owner = "owner_example" // String | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
let company = "company_example" // String | Company name in the WHOIS record. Matched as a phrase unless exact is true. (optional)
let mode = "mode_example" // String | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant's name, email and company_name. (optional) (default to ._default)
let exact = true // Bool | Set true to match keyword, owner or company exactly. Defaults to false. (optional) (default to false)

// Reverse WHOIS lookup by keyword, email, owner or company
WHOISAPI.whoisReverse(keyword: keyword, page: page, format: format, email: email, owner: owner, company: company, mode: mode, exact: exact) { (response, error) in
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
 **keyword** | **String** | Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional] 
 **page** | **Int** | Page number | [optional] 
 **format** | **String** |  | [optional] 
 **email** | **String** | Email address in the WHOIS record, matched exactly or as a regex. | [optional] 
 **owner** | **String** | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] 
 **company** | **String** | Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] 
 **mode** | **String** | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant&#39;s name, email and company_name. | [optional] [default to ._default]
 **exact** | **Bool** | Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to false]

### Return type

[**ReverseWhoisResponse**](ReverseWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

