# DNSAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**dnsBulk**](DNSAPI.md#dnsbulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup
[**dnsHistorical**](DNSAPI.md#dnshistorical) | **GET** /v2.0/dns/historical | Historical DNS Lookup
[**dnsHistoricalV22**](DNSAPI.md#dnshistoricalv22) | **GET** /v2.2/dns/historical | Historical DNS Lookup (v2.2)
[**dnsHistoricalV23**](DNSAPI.md#dnshistoricalv23) | **GET** /v2.3/dns/historical | Historical DNS Lookup (v2.3)
[**dnsLive**](DNSAPI.md#dnslive) | **GET** /v2.0/dns/live | Live DNS Lookup
[**dnsReverse**](DNSAPI.md#dnsreverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup
[**dnsReverseV22**](DNSAPI.md#dnsreversev22) | **GET** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2)
[**dnsReverseV23**](DNSAPI.md#dnsreversev23) | **GET** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3)


# **dnsBulk**
```swift
    open class func dnsBulk(type: String, dnsBulkRequest: DnsBulkRequest, format: Format_dnsBulk? = nil, completion: @escaping (_ data: BulkDnsResponse?, _ error: Error?) -> Void)
```

Bulk DNS Lookup

Up to 100 domains + 100 IPs in one request.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let type = "type_example" // String |  (default to "all")
let dnsBulkRequest = dnsBulk_request(domainNames: ["domainNames_example"], ipAddresses: ["ipAddresses_example"]) // DnsBulkRequest | 
let format = "format_example" // String |  (optional) (default to .json)

// Bulk DNS Lookup
DNSAPI.dnsBulk(type: type, dnsBulkRequest: dnsBulkRequest, format: format) { (response, error) in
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
 **type** | **String** |  | [default to &quot;all&quot;]
 **dnsBulkRequest** | [**DnsBulkRequest**](DnsBulkRequest.md) |  | 
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**BulkDnsResponse**](BulkDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsHistorical**
```swift
    open class func dnsHistorical(domainName: String, type: String, page: Int? = nil, format: Format_dnsHistorical? = nil, completion: @escaping (_ data: HistoricalDnsResponse?, _ error: Error?) -> Void)
```

Historical DNS Lookup

All historical DNS records. 2 credits per page (100 records/page).

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | 
let type = "type_example" // String |  (default to "all")
let page = 987 // Int |  (optional) (default to 1)
let format = "format_example" // String |  (optional) (default to .json)

// Historical DNS Lookup
DNSAPI.dnsHistorical(domainName: domainName, type: type, page: page, format: format) { (response, error) in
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
 **type** | **String** |  | [default to &quot;all&quot;]
 **page** | **Int** |  | [optional] [default to 1]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**HistoricalDnsResponse**](HistoricalDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsHistoricalV22**
```swift
    open class func dnsHistoricalV22(domainName: String, type: String, page: Int? = nil, sort: Sort_dnsHistoricalV22? = nil, sortBy: SortBy_dnsHistoricalV22? = nil, format: Format_dnsHistoricalV22? = nil, completion: @escaping (_ data: HistoricalDnsResponseV22?, _ error: Error?) -> Void)
```

Historical DNS Lookup (v2.2)

Same records as /v2.0/dns/historical, with two differences. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 2 credits per page (100 records/page).

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | Domain to look up.
let type = "type_example" // String | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. (default to "all")
let page = 987 // Int | Page of results to return. Defaults to 1. (optional) (default to 1)
let sort = "sort_example" // String | Sort direction. Omit to leave the results unsorted. (optional)
let sortBy = "sortBy_example" // String | Field to sort on. Only applies when sort is given. (optional) (default to .lastseen)
let format = "format_example" // String |  (optional) (default to .json)

// Historical DNS Lookup (v2.2)
DNSAPI.dnsHistoricalV22(domainName: domainName, type: type, page: page, sort: sort, sortBy: sortBy, format: format) { (response, error) in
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
 **domainName** | **String** | Domain to look up. | 
 **type** | **String** | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &quot;all&quot;]
 **page** | **Int** | Page of results to return. Defaults to 1. | [optional] [default to 1]
 **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] 
 **sortBy** | **String** | Field to sort on. Only applies when sort is given. | [optional] [default to .lastseen]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsHistoricalV23**
```swift
    open class func dnsHistoricalV23(domainName: String, type: String, page: Int? = nil, sort: Sort_dnsHistoricalV23? = nil, sortBy: SortBy_dnsHistoricalV23? = nil, format: Format_dnsHistoricalV23? = nil, completion: @escaping (_ data: HistoricalDnsResponseV22?, _ error: Error?) -> Void)
```

Historical DNS Lookup (v2.3)

Same response as /v2.2/dns/historical. The difference is in error handling. Up to v2.2 a query that failed or ran past the server time limit still returned HTTP 200 with totalRecords 0, which was indistinguishable from a domain with no history. From v2.3 that case returns HTTP 408 instead. 2 credits per page (100 records/page).

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | Domain to look up.
let type = "type_example" // String | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. (default to "all")
let page = 987 // Int | Page of results to return. Defaults to 1. (optional) (default to 1)
let sort = "sort_example" // String | Sort direction. Omit to leave the results unsorted. (optional)
let sortBy = "sortBy_example" // String | Field to sort on. Only applies when sort is given. (optional) (default to .lastseen)
let format = "format_example" // String |  (optional) (default to .json)

// Historical DNS Lookup (v2.3)
DNSAPI.dnsHistoricalV23(domainName: domainName, type: type, page: page, sort: sort, sortBy: sortBy, format: format) { (response, error) in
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
 **domainName** | **String** | Domain to look up. | 
 **type** | **String** | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &quot;all&quot;]
 **page** | **Int** | Page of results to return. Defaults to 1. | [optional] [default to 1]
 **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] 
 **sortBy** | **String** | Field to sort on. Only applies when sort is given. | [optional] [default to .lastseen]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsLive**
```swift
    open class func dnsLive(type: String, domainName: String? = nil, ipAddress: String? = nil, format: Format_dnsLive? = nil, completion: @escaping (_ data: DnsResponse?, _ error: Error?) -> Void)
```

Live DNS Lookup

Real-time DNS record lookup. 1 credit per query.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let type = "type_example" // String | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME (default to "all")
let domainName = "domainName_example" // String |  (optional)
let ipAddress = "ipAddress_example" // String | Use for PTR lookups (optional)
let format = "format_example" // String |  (optional) (default to .json)

// Live DNS Lookup
DNSAPI.dnsLive(type: type, domainName: domainName, ipAddress: ipAddress, format: format) { (response, error) in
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
 **type** | **String** | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME | [default to &quot;all&quot;]
 **domainName** | **String** |  | [optional] 
 **ipAddress** | **String** | Use for PTR lookups | [optional] 
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**DnsResponse**](DnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsReverse**
```swift
    open class func dnsReverse(value: String, type: ModelType_dnsReverse, exact: Bool? = nil, page: Int? = nil, format: Format_dnsReverse? = nil, sort: Sort_dnsReverse? = nil, completion: @escaping (_ data: ReverseDnsResponse?, _ error: Error?) -> Void)
```

Reverse DNS Lookup

Search domains by IP or DNS value. 5 credits per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let value = "value_example" // String | IP, CIDR, or record value
let type = "type_example" // String | 
let exact = true // Bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
let page = 987 // Int |  (optional) (default to 1)
let format = "format_example" // String |  (optional) (default to .json)
let sort = "sort_example" // String | Sort direction. Omit to leave the results unsorted. (optional)

// Reverse DNS Lookup
DNSAPI.dnsReverse(value: value, type: type, exact: exact, page: page, format: format, sort: sort) { (response, error) in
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
 **value** | **String** | IP, CIDR, or record value | 
 **type** | **String** |  | 
 **exact** | **Bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false]
 **page** | **Int** |  | [optional] [default to 1]
 **format** | **String** |  | [optional] [default to .json]
 **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] 

### Return type

[**ReverseDnsResponse**](ReverseDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsReverseV22**
```swift
    open class func dnsReverseV22(value: String, type: ModelType_dnsReverseV22, exact: Bool? = nil, page: Int? = nil, sort: Sort_dnsReverseV22? = nil, sortBy: SortBy_dnsReverseV22? = nil, format: Format_dnsReverseV22? = nil, completion: @escaping (_ data: ReverseDnsResponseV22?, _ error: Error?) -> Void)
```

Reverse DNS Lookup (v2.2)

Same search as /v2.1/dns/reverse. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 5 credits per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let value = "value_example" // String | IP, CIDR, or record value
let type = "type_example" // String | DNS record type to search by.
let exact = true // Bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
let page = 987 // Int | Page of results to return. Defaults to 1. (optional) (default to 1)
let sort = "sort_example" // String | Sort direction. Omit to leave the results unsorted. (optional)
let sortBy = "sortBy_example" // String | Field to sort on. Only applies when sort is given. (optional) (default to .lastseen)
let format = "format_example" // String |  (optional) (default to .json)

// Reverse DNS Lookup (v2.2)
DNSAPI.dnsReverseV22(value: value, type: type, exact: exact, page: page, sort: sort, sortBy: sortBy, format: format) { (response, error) in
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
 **value** | **String** | IP, CIDR, or record value | 
 **type** | **String** | DNS record type to search by. | 
 **exact** | **Bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false]
 **page** | **Int** | Page of results to return. Defaults to 1. | [optional] [default to 1]
 **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] 
 **sortBy** | **String** | Field to sort on. Only applies when sort is given. | [optional] [default to .lastseen]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**ReverseDnsResponseV22**](ReverseDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsReverseV23**
```swift
    open class func dnsReverseV23(value: String, type: ModelType_dnsReverseV23, exact: Bool? = nil, page: Int? = nil, sort: Sort_dnsReverseV23? = nil, sortBy: SortBy_dnsReverseV23? = nil, format: Format_dnsReverseV23? = nil, completion: @escaping (_ data: ReverseDnsResponseV23?, _ error: Error?) -> Void)
```

Reverse DNS Lookup (v2.3)

Same search as /v2.2/dns/reverse, with a bounded total. Counting every match of a broad search can take minutes, so from v2.3 the count stops at 10,000 and totalRecordsCapped reports whether it did. When totalRecordsCapped is true the real total is higher than totalRecords and totalPages is capped with it. Earlier versions still return the exact total. A query that runs past the server time limit returns HTTP 408. 5 credits per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let value = "value_example" // String | IP, CIDR, or record value
let type = "type_example" // String | DNS record type to search by.
let exact = true // Bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
let page = 987 // Int | Page of results to return. Defaults to 1. (optional) (default to 1)
let sort = "sort_example" // String | Sort direction. Omit to leave the results unsorted. (optional)
let sortBy = "sortBy_example" // String | Field to sort on. Only applies when sort is given. (optional) (default to .lastseen)
let format = "format_example" // String |  (optional) (default to .json)

// Reverse DNS Lookup (v2.3)
DNSAPI.dnsReverseV23(value: value, type: type, exact: exact, page: page, sort: sort, sortBy: sortBy, format: format) { (response, error) in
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
 **value** | **String** | IP, CIDR, or record value | 
 **type** | **String** | DNS record type to search by. | 
 **exact** | **Bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false]
 **page** | **Int** | Page of results to return. Defaults to 1. | [optional] [default to 1]
 **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] 
 **sortBy** | **String** | Field to sort on. Only applies when sort is given. | [optional] [default to .lastseen]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**ReverseDnsResponseV23**](ReverseDnsResponseV23.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

