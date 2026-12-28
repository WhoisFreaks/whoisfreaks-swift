# DNSAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**dnsBulk**](DNSAPI.md#dnsbulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup
[**dnsHistorical**](DNSAPI.md#dnshistorical) | **GET** /v2.0/dns/historical | Historical DNS Lookup
[**dnsHistoricalV22**](DNSAPI.md#dnshistoricalv22) | **GET** /v2.2/dns/historical | Historical DNS Lookup (v2.2)
[**dnsHistoricalV23**](DNSAPI.md#dnshistoricalv23) | **GET** /v2.3/dns/historical | Historical DNS Lookup (v2.3)
[**dnsHistoricalV24**](DNSAPI.md#dnshistoricalv24) | **GET** /v2.4/dns/historical | Historical DNS Lookup (v2.4)
[**dnsLive**](DNSAPI.md#dnslive) | **GET** /v2.0/dns/live | Live DNS Lookup
[**dnsReverse**](DNSAPI.md#dnsreverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup
[**dnsReverseV22**](DNSAPI.md#dnsreversev22) | **GET** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2)
[**dnsReverseV23**](DNSAPI.md#dnsreversev23) | **GET** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3)
[**dnsReverseV24**](DNSAPI.md#dnsreversev24) | **GET** /v2.4/dns/reverse | Reverse DNS Lookup (v2.4)


# **dnsBulk**
```swift
    open class func dnsBulk(type: String, dnsBulkRequest: DnsBulkRequest, format: Format_dnsBulk? = nil, cnameDepth: Int? = nil, isAuthoritative: Bool? = nil, completion: @escaping (_ data: BulkDnsResponse?, _ error: Error?) -> Void)
```

Bulk DNS Lookup

Up to 100 domains + 100 IPs in one request.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let type = "type_example" // String | 
let dnsBulkRequest = dnsBulk_request(domainNames: ["domainNames_example"], ipAddresses: ["ipAddresses_example"]) // DnsBulkRequest | 
let format = "format_example" // String |  (optional) (default to .json)
let cnameDepth = 987 // Int | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative=true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth. (optional) (default to 0)
let isAuthoritative = true // Bool | Set true to read the records from each zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database. (optional) (default to false)

// Bulk DNS Lookup
DNSAPI.dnsBulk(type: type, dnsBulkRequest: dnsBulkRequest, format: format, cnameDepth: cnameDepth, isAuthoritative: isAuthoritative) { (response, error) in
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
 **type** | **String** |  | 
 **dnsBulkRequest** | [**DnsBulkRequest**](DnsBulkRequest.md) |  | 
 **format** | **String** |  | [optional] [default to .json]
 **cnameDepth** | **Int** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative&#x3D;true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth. | [optional] [default to 0]
 **isAuthoritative** | **Bool** | Set true to read the records from each zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database. | [optional] [default to false]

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
let type = "type_example" // String | 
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
 **type** | **String** |  | 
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
let type = "type_example" // String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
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
 **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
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
let type = "type_example" // String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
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
 **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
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

# **dnsHistoricalV24**
```swift
    open class func dnsHistoricalV24(domainName: String, type: String, page: Int? = nil, sort: Sort_dnsHistoricalV24? = nil, sortBy: SortBy_dnsHistoricalV24? = nil, format: Format_dnsHistoricalV24? = nil, completion: @escaping (_ data: HistoricalDnsResponseV24?, _ error: Error?) -> Void)
```

Historical DNS Lookup (v2.4)

Every record carries its own firstSeen and lastSeen. An entry still groups the records last seen on the same day, and its firstSeen is the earliest one among them. Up to v2.3 only the entry had dates, so records that shared a last seen day also shared one firstSeen. A name without history and a page after the last one both return HTTP 404. 2 credits per page (100 records/page).

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | Domain to look up.
let type = "type_example" // String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
let page = 987 // Int | Page of results to return. Defaults to 1. (optional) (default to 1)
let sort = "sort_example" // String | Sort direction. Omit to leave the results unsorted. (optional)
let sortBy = "sortBy_example" // String | Field to sort on. Only applies when sort is given. (optional) (default to .lastseen)
let format = "format_example" // String |  (optional) (default to .json)

// Historical DNS Lookup (v2.4)
DNSAPI.dnsHistoricalV24(domainName: domainName, type: type, page: page, sort: sort, sortBy: sortBy, format: format) { (response, error) in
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
 **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
 **page** | **Int** | Page of results to return. Defaults to 1. | [optional] [default to 1]
 **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] 
 **sortBy** | **String** | Field to sort on. Only applies when sort is given. | [optional] [default to .lastseen]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**HistoricalDnsResponseV24**](HistoricalDnsResponseV24.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **dnsLive**
```swift
    open class func dnsLive(type: String, domainName: String? = nil, ipAddress: String? = nil, format: Format_dnsLive? = nil, cnameDepth: Int? = nil, relativeRecords: Bool? = nil, isAuthoritative: Bool? = nil, completion: @escaping (_ data: DnsResponse?, _ error: Error?) -> Void)
```

Live DNS Lookup

Real-time DNS record lookup. 1 credit per query.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let type = "type_example" // String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
let domainName = "domainName_example" // String |  (optional)
let ipAddress = "ipAddress_example" // String | Use for PTR lookups (optional)
let format = "format_example" // String |  (optional) (default to .json)
let cnameDepth = 987 // Int | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords=false or isAuthoritative=true to leave them out. (optional) (default to 0)
let relativeRecords = true // Bool | Keeps the records picked up for other names along the way, such as a CNAME target's own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way. (optional) (default to true)
let isAuthoritative = true // Bool | Set true to read the records from the zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database. (optional) (default to false)

// Live DNS Lookup
DNSAPI.dnsLive(type: type, domainName: domainName, ipAddress: ipAddress, format: format, cnameDepth: cnameDepth, relativeRecords: relativeRecords, isAuthoritative: isAuthoritative) { (response, error) in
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
 **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. | 
 **domainName** | **String** |  | [optional] 
 **ipAddress** | **String** | Use for PTR lookups | [optional] 
 **format** | **String** |  | [optional] [default to .json]
 **cnameDepth** | **Int** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords&#x3D;false or isAuthoritative&#x3D;true to leave them out. | [optional] [default to 0]
 **relativeRecords** | **Bool** | Keeps the records picked up for other names along the way, such as a CNAME target&#39;s own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way. | [optional] [default to true]
 **isAuthoritative** | **Bool** | Set true to read the records from the zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database. | [optional] [default to false]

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

let value = "value_example" // String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
 **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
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

let value = "value_example" // String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
 **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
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

let value = "value_example" // String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
 **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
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

# **dnsReverseV24**
```swift
    open class func dnsReverseV24(value: String, type: ModelType_dnsReverseV24, exact: Bool? = nil, page: Int? = nil, sort: Sort_dnsReverseV24? = nil, sortBy: SortBy_dnsReverseV24? = nil, format: Format_dnsReverseV24? = nil, completion: @escaping (_ data: ReverseDnsResponseV24?, _ error: Error?) -> Void)
```

Reverse DNS Lookup (v2.4)

Same search as /v2.3/dns/reverse. Every record carries its own firstSeen and lastSeen, and the dates of an entry span all of its records. The total still stops at 10,000 and totalRecordsCapped reports whether it did. A search without matches and a page after the last one both return HTTP 404. 5 credits per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let value = "value_example" // String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
let type = "type_example" // String | DNS record type to search by.
let exact = true // Bool | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional) (default to false)
let page = 987 // Int | Page of results to return. Defaults to 1. (optional) (default to 1)
let sort = "sort_example" // String | Sort direction. Omit to leave the results unsorted. (optional)
let sortBy = "sortBy_example" // String | Field to sort on. Only applies when sort is given. (optional) (default to .lastseen)
let format = "format_example" // String |  (optional) (default to .json)

// Reverse DNS Lookup (v2.4)
DNSAPI.dnsReverseV24(value: value, type: type, exact: exact, page: page, sort: sort, sortBy: sortBy, format: format) { (response, error) in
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
 **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. | 
 **type** | **String** | DNS record type to search by. | 
 **exact** | **Bool** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false]
 **page** | **Int** | Page of results to return. Defaults to 1. | [optional] [default to 1]
 **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] 
 **sortBy** | **String** | Field to sort on. Only applies when sort is given. | [optional] [default to .lastseen]
 **format** | **String** |  | [optional] [default to .json]

### Return type

[**ReverseDnsResponseV24**](ReverseDnsResponseV24.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

