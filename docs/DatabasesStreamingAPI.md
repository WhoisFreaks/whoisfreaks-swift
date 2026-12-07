# DatabasesStreamingAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**streamDomainerCctld**](DatabasesStreamingAPI.md#streamdomainercctld) | **GET** /v3.3/stream/domainer/cctld | Stream newly registered ccTLD domains (CSV)
[**streamDomainerCctldCleaned**](DatabasesStreamingAPI.md#streamdomainercctldcleaned) | **GET** /v3.3/stream/domainer/cctld/cleaned | Stream cleaned newly registered ccTLD domains (CSV)
[**streamDomainerCctldCleanedEmail**](DatabasesStreamingAPI.md#streamdomainercctldcleanedemail) | **GET** /v3.3/stream/domainer/cctld/cleaned/email | Stream cleaned newly registered ccTLD domains with an email (CSV)
[**streamDomainerCctldCleanedPhone**](DatabasesStreamingAPI.md#streamdomainercctldcleanedphone) | **GET** /v3.3/stream/domainer/cctld/cleaned/phone | Stream cleaned newly registered ccTLD domains with a phone (CSV)
[**streamDomainerCctldCleanedSample**](DatabasesStreamingAPI.md#streamdomainercctldcleanedsample) | **GET** /v3.3/stream/domainer/sample/cctld/cleaned | Stream a sample of cleaned newly registered ccTLD domains (CSV)
[**streamDomainerCctldSample**](DatabasesStreamingAPI.md#streamdomainercctldsample) | **GET** /v3.3/stream/domainer/sample/cctld | Stream a sample of newly registered ccTLD domains (CSV)
[**streamDomainerDropped**](DatabasesStreamingAPI.md#streamdomainerdropped) | **GET** /v3.3/stream/domainer/dropped | Stream dropped domains (CSV)
[**streamDomainerDroppedBacklinks**](DatabasesStreamingAPI.md#streamdomainerdroppedbacklinks) | **GET** /v3.3/stream/domainer/dropped/backlinks | Stream dropped domains with backlinks (CSV)
[**streamDomainerDroppedBacklinksSample**](DatabasesStreamingAPI.md#streamdomainerdroppedbacklinkssample) | **GET** /v3.3/stream/domainer/sample/dropped/backlinks | Stream a sample of dropped domains with backlinks (CSV)
[**streamDomainerDroppedSample**](DatabasesStreamingAPI.md#streamdomainerdroppedsample) | **GET** /v3.3/stream/domainer/sample/dropped | Stream a sample of dropped domains (CSV)
[**streamDomainerExpired**](DatabasesStreamingAPI.md#streamdomainerexpired) | **GET** /v3.3/stream/domainer/expired | Stream expiring domains (CSV)
[**streamDomainerExpiredCleaned**](DatabasesStreamingAPI.md#streamdomainerexpiredcleaned) | **GET** /v3.3/stream/domainer/expired/cleaned | Stream cleaned expiring domains (CSV)
[**streamDomainerExpiredCleanedEmail**](DatabasesStreamingAPI.md#streamdomainerexpiredcleanedemail) | **GET** /v3.3/stream/domainer/expired/cleaned/email | Stream cleaned expiring domains with an email (CSV)
[**streamDomainerExpiredCleanedPhone**](DatabasesStreamingAPI.md#streamdomainerexpiredcleanedphone) | **GET** /v3.3/stream/domainer/expired/cleaned/phone | Stream cleaned expiring domains with a phone (CSV)
[**streamDomainerExpiredCleanedSample**](DatabasesStreamingAPI.md#streamdomainerexpiredcleanedsample) | **GET** /v3.3/stream/domainer/sample/expired/cleaned | Stream a sample of cleaned expiring domains (CSV)
[**streamDomainerExpiredSample**](DatabasesStreamingAPI.md#streamdomainerexpiredsample) | **GET** /v3.3/stream/domainer/sample/expired | Stream a sample of expiring domains (CSV)
[**streamDomainerGtld**](DatabasesStreamingAPI.md#streamdomainergtld) | **GET** /v3.3/stream/domainer/gtld | Stream newly registered gTLD domains (CSV)
[**streamDomainerGtldCleaned**](DatabasesStreamingAPI.md#streamdomainergtldcleaned) | **GET** /v3.3/stream/domainer/gtld/cleaned | Stream cleaned newly registered gTLD domains (CSV)
[**streamDomainerGtldCleanedEmail**](DatabasesStreamingAPI.md#streamdomainergtldcleanedemail) | **GET** /v3.3/stream/domainer/gtld/cleaned/email | Stream cleaned newly registered gTLD domains with an email (CSV)
[**streamDomainerGtldCleanedPhone**](DatabasesStreamingAPI.md#streamdomainergtldcleanedphone) | **GET** /v3.3/stream/domainer/gtld/cleaned/phone | Stream cleaned newly registered gTLD domains with a phone (CSV)
[**streamDomainerGtldCleanedSample**](DatabasesStreamingAPI.md#streamdomainergtldcleanedsample) | **GET** /v3.3/stream/domainer/sample/gtld/cleaned | Stream a sample of cleaned newly registered gTLD domains (CSV)
[**streamDomainerGtldSample**](DatabasesStreamingAPI.md#streamdomainergtldsample) | **GET** /v3.3/stream/domainer/sample/gtld | Stream a sample of newly registered gTLD domains (CSV)
[**streamThreatFeedMalware**](DatabasesStreamingAPI.md#streamthreatfeedmalware) | **GET** /v3.4/stream/threat-feed/malware | Stream the daily malware threat feed (CSV)
[**streamThreatFeedMalwareSample**](DatabasesStreamingAPI.md#streamthreatfeedmalwaresample) | **GET** /v3.4/stream/threat-feed/malware/sample | Stream a sample of the malware threat feed (CSV)
[**streamThreatFeedPhishing**](DatabasesStreamingAPI.md#streamthreatfeedphishing) | **GET** /v3.4/stream/threat-feed/phishing | Stream the daily phishing threat feed (CSV)
[**streamThreatFeedPhishingSample**](DatabasesStreamingAPI.md#streamthreatfeedphishingsample) | **GET** /v3.4/stream/threat-feed/phishing/sample | Stream a sample of the phishing threat feed (CSV)
[**streamThreatFeedSpam**](DatabasesStreamingAPI.md#streamthreatfeedspam) | **GET** /v3.4/stream/threat-feed/spam | Stream the daily spam threat feed (CSV)
[**streamThreatFeedSpamSample**](DatabasesStreamingAPI.md#streamthreatfeedspamsample) | **GET** /v3.4/stream/threat-feed/spam/sample | Stream a sample of the spam threat feed (CSV)


# **streamDomainerCctld**
```swift
    open class func streamDomainerCctld(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream newly registered ccTLD domains (CSV)

Streams the daily file of newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream newly registered ccTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerCctld(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerCctldCleaned**
```swift
    open class func streamDomainerCctldCleaned(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned newly registered ccTLD domains (CSV)

Streams the daily file of cleaned newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned newly registered ccTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerCctldCleaned(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerCctldCleanedEmail**
```swift
    open class func streamDomainerCctldCleanedEmail(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned newly registered ccTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned newly registered ccTLD domains with an email (CSV)
DatabasesStreamingAPI.streamDomainerCctldCleanedEmail(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerCctldCleanedPhone**
```swift
    open class func streamDomainerCctldCleanedPhone(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned newly registered ccTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned newly registered ccTLD domains with a phone (CSV)
DatabasesStreamingAPI.streamDomainerCctldCleanedPhone(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerCctldCleanedSample**
```swift
    open class func streamDomainerCctldCleanedSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of cleaned newly registered ccTLD domains (CSV)

Streams a fixed sample of cleaned newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of cleaned newly registered ccTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerCctldCleanedSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerCctldSample**
```swift
    open class func streamDomainerCctldSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of newly registered ccTLD domains (CSV)

Streams a fixed sample of newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of newly registered ccTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerCctldSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerDropped**
```swift
    open class func streamDomainerDropped(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream dropped domains (CSV)

Streams the daily file of dropped domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream dropped domains (CSV)
DatabasesStreamingAPI.streamDomainerDropped(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerDroppedBacklinks**
```swift
    open class func streamDomainerDroppedBacklinks(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream dropped domains with backlinks (CSV)

Streams the daily file of dropped domains with backlinks for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream dropped domains with backlinks (CSV)
DatabasesStreamingAPI.streamDomainerDroppedBacklinks(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerDroppedBacklinksSample**
```swift
    open class func streamDomainerDroppedBacklinksSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of dropped domains with backlinks (CSV)

Streams a fixed sample of dropped domains with backlinks. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of dropped domains with backlinks (CSV)
DatabasesStreamingAPI.streamDomainerDroppedBacklinksSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerDroppedSample**
```swift
    open class func streamDomainerDroppedSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of dropped domains (CSV)

Streams a fixed sample of dropped domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of dropped domains (CSV)
DatabasesStreamingAPI.streamDomainerDroppedSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerExpired**
```swift
    open class func streamDomainerExpired(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream expiring domains (CSV)

Streams the daily file of expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream expiring domains (CSV)
DatabasesStreamingAPI.streamDomainerExpired(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerExpiredCleaned**
```swift
    open class func streamDomainerExpiredCleaned(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned expiring domains (CSV)

Streams the daily file of cleaned expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned expiring domains (CSV)
DatabasesStreamingAPI.streamDomainerExpiredCleaned(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerExpiredCleanedEmail**
```swift
    open class func streamDomainerExpiredCleanedEmail(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned expiring domains with an email (CSV)

Streams the daily file of cleaned expiring domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned expiring domains with an email (CSV)
DatabasesStreamingAPI.streamDomainerExpiredCleanedEmail(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerExpiredCleanedPhone**
```swift
    open class func streamDomainerExpiredCleanedPhone(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned expiring domains with a phone (CSV)

Streams the daily file of cleaned expiring domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned expiring domains with a phone (CSV)
DatabasesStreamingAPI.streamDomainerExpiredCleanedPhone(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerExpiredCleanedSample**
```swift
    open class func streamDomainerExpiredCleanedSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of cleaned expiring domains (CSV)

Streams a fixed sample of cleaned expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of cleaned expiring domains (CSV)
DatabasesStreamingAPI.streamDomainerExpiredCleanedSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerExpiredSample**
```swift
    open class func streamDomainerExpiredSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of expiring domains (CSV)

Streams a fixed sample of expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of expiring domains (CSV)
DatabasesStreamingAPI.streamDomainerExpiredSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerGtld**
```swift
    open class func streamDomainerGtld(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream newly registered gTLD domains (CSV)

Streams the daily file of newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream newly registered gTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerGtld(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerGtldCleaned**
```swift
    open class func streamDomainerGtldCleaned(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned newly registered gTLD domains (CSV)

Streams the daily file of cleaned newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned newly registered gTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerGtldCleaned(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerGtldCleanedEmail**
```swift
    open class func streamDomainerGtldCleanedEmail(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned newly registered gTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered gTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned newly registered gTLD domains with an email (CSV)
DatabasesStreamingAPI.streamDomainerGtldCleanedEmail(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerGtldCleanedPhone**
```swift
    open class func streamDomainerGtldCleanedPhone(date: OpenAPIDateWithoutTime, whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream cleaned newly registered gTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered gTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream cleaned newly registered gTLD domains with a phone (CSV)
DatabasesStreamingAPI.streamDomainerGtldCleanedPhone(date: date, whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerGtldCleanedSample**
```swift
    open class func streamDomainerGtldCleanedSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of cleaned newly registered gTLD domains (CSV)

Streams a fixed sample of cleaned newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of cleaned newly registered gTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerGtldCleanedSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamDomainerGtldSample**
```swift
    open class func streamDomainerGtldSample(whois: Bool? = nil, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of newly registered gTLD domains (CSV)

Streams a fixed sample of newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let whois = true // Bool | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional) (default to false)
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of newly registered gTLD domains (CSV)
DatabasesStreamingAPI.streamDomainerGtldSample(whois: whois, offset: offset, limit: limit) { (response, error) in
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
 **whois** | **Bool** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false]
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamThreatFeedMalware**
```swift
    open class func streamThreatFeedMalware(date: OpenAPIDateWithoutTime, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream the daily malware threat feed (CSV)

Streams the daily malware threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream the daily malware threat feed (CSV)
DatabasesStreamingAPI.streamThreatFeedMalware(date: date, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamThreatFeedMalwareSample**
```swift
    open class func streamThreatFeedMalwareSample(offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of the malware threat feed (CSV)

Streams a fixed sample of the malware threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of the malware threat feed (CSV)
DatabasesStreamingAPI.streamThreatFeedMalwareSample(offset: offset, limit: limit) { (response, error) in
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
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamThreatFeedPhishing**
```swift
    open class func streamThreatFeedPhishing(date: OpenAPIDateWithoutTime, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream the daily phishing threat feed (CSV)

Streams the daily phishing threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream the daily phishing threat feed (CSV)
DatabasesStreamingAPI.streamThreatFeedPhishing(date: date, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamThreatFeedPhishingSample**
```swift
    open class func streamThreatFeedPhishingSample(offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of the phishing threat feed (CSV)

Streams a fixed sample of the phishing threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of the phishing threat feed (CSV)
DatabasesStreamingAPI.streamThreatFeedPhishingSample(offset: offset, limit: limit) { (response, error) in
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
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamThreatFeedSpam**
```swift
    open class func streamThreatFeedSpam(date: OpenAPIDateWithoutTime, offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream the daily spam threat feed (CSV)

Streams the daily spam threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let date = 987 // OpenAPIDateWithoutTime | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream the daily spam threat feed (CSV)
DatabasesStreamingAPI.streamThreatFeedSpam(date: date, offset: offset, limit: limit) { (response, error) in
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
 **date** | **OpenAPIDateWithoutTime** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | 
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **streamThreatFeedSpamSample**
```swift
    open class func streamThreatFeedSpamSample(offset: Int64? = nil, limit: Int64? = nil, completion: @escaping (_ data: String?, _ error: Error?) -> Void)
```

Stream a sample of the spam threat feed (CSV)

Streams a fixed sample of the spam threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let offset = 987 // Int64 | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional)
let limit = 987 // Int64 | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional)

// Stream a sample of the spam threat feed (CSV)
DatabasesStreamingAPI.streamThreatFeedSpamSample(offset: offset, limit: limit) { (response, error) in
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
 **offset** | **Int64** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] 
 **limit** | **Int64** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] 

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

