# TyposquattingAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**subdomainTyposquatting**](TyposquattingAPI.md#subdomaintyposquatting) | **GET** /v3.0/subdomains/typos | Subdomain Typosquatting Lookup
[**typosquatting**](TyposquattingAPI.md#typosquatting) | **GET** /v3.0/domain/typos | Typosquatting Lookup
[**typosquattingV31**](TyposquattingAPI.md#typosquattingv31) | **GET** /v3.1/domain/typos | Typosquatting Lookup with Variant Type (v3.1)


# **subdomainTyposquatting**
```swift
    open class func subdomainTyposquatting(keyword: String? = nil, pattern: String? = nil, pageToken: String? = nil, fetchSize: Int? = nil, completion: @escaping (_ data: TyposquatSubdomainsResponse?, _ error: Error?) -> Void)
```

Subdomain Typosquatting Lookup

Find subdomains that carry a typo variant of a brand as one of their labels, such as login.paypa1.example.com. Phishing pages often hide the brand in the subdomain of an unrelated domain, so these hosts never show up in a domain typosquatting search. Pass either keyword or pattern, not both. 5 credits per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let keyword = "keyword_example" // String | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. (optional)
let pattern = "pattern_example" // String | Wildcard search string, where '*' matches any characters and '?' matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. (optional)
let pageToken = "pageToken_example" // String | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. (optional)
let fetchSize = 987 // Int | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. (optional) (default to 100)

// Subdomain Typosquatting Lookup
TyposquattingAPI.subdomainTyposquatting(keyword: keyword, pattern: pattern, pageToken: pageToken, fetchSize: fetchSize) { (response, error) in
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
 **keyword** | **String** | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. | [optional] 
 **pattern** | **String** | Wildcard search string, where &#39;*&#39; matches any characters and &#39;?&#39; matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. | [optional] 
 **pageToken** | **String** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. | [optional] 
 **fetchSize** | **Int** | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. | [optional] [default to 100]

### Return type

[**TyposquatSubdomainsResponse**](TyposquatSubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **typosquatting**
```swift
    open class func typosquatting(keyword: String? = nil, pattern: String? = nil, pageToken: String? = nil, includeCombos: Bool? = nil, completion: @escaping (_ data: TyposquattingResponse?, _ error: Error?) -> Void)
```

Typosquatting Lookup

Find typo variants of a brand. 5 credits per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let keyword = "keyword_example" // String |  (optional)
let pattern = "pattern_example" // String |  (optional)
let pageToken = "pageToken_example" // String |  (optional)
let includeCombos = true // Bool | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. (optional) (default to false)

// Typosquatting Lookup
TyposquattingAPI.typosquatting(keyword: keyword, pattern: pattern, pageToken: pageToken, includeCombos: includeCombos) { (response, error) in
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
 **keyword** | **String** |  | [optional] 
 **pattern** | **String** |  | [optional] 
 **pageToken** | **String** |  | [optional] 
 **includeCombos** | **Bool** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [optional] [default to false]

### Return type

[**TyposquattingResponse**](TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **typosquattingV31**
```swift
    open class func typosquattingV31(keyword: String? = nil, pattern: String? = nil, pageToken: String? = nil, includeCombos: Bool? = nil, completion: @escaping (_ data: TyposquattingResponseV31?, _ error: Error?) -> Void)
```

Typosquatting Lookup with Variant Type (v3.1)

Find registered domains that look like a brand. Same request, results and price as v3.0; v3.1 also returns variantType for each domain, which says what kind of lookalike it is. Pass either keyword or pattern, not both. 5 credits per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let keyword = "keyword_example" // String | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both. (optional)
let pattern = "pattern_example" // String | Wildcard search string, where '*' matches any characters. Pass either keyword or pattern, not both. (optional)
let pageToken = "pageToken_example" // String | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it. (optional)
let includeCombos = true // Bool | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. (optional) (default to false)

// Typosquatting Lookup with Variant Type (v3.1)
TyposquattingAPI.typosquattingV31(keyword: keyword, pattern: pattern, pageToken: pageToken, includeCombos: includeCombos) { (response, error) in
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
 **keyword** | **String** | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both. | [optional] 
 **pattern** | **String** | Wildcard search string, where &#39;*&#39; matches any characters. Pass either keyword or pattern, not both. | [optional] 
 **pageToken** | **String** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it. | [optional] 
 **includeCombos** | **Bool** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [optional] [default to false]

### Return type

[**TyposquattingResponseV31**](TyposquattingResponseV31.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

