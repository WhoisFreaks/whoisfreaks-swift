# ContactDetailsAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**contactDetails**](ContactDetailsAPI.md#contactdetails) | **GET** /v1.0/contact-details | Contact Details Lookup


# **contactDetails**
```swift
    open class func contactDetails(domainName: String, type: ModelType_contactDetails? = nil, page: Int? = nil, completion: @escaping (_ data: ContactDetailsResponse?, _ error: Error?) -> Void)
```

Contact Details Lookup

Returns the emails, phone numbers and fax numbers a website publishes for itself, each with the page it was found on and the dates it was first and last seen in our crawl. Phone and fax numbers are in E.164 form. Contacts that belong to someone else (other companies' emails, values from long lists and directories, values shared by many websites, and people-search or public-records sites) are filtered out. Up to 100 contacts per page.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let domainName = "domainName_example" // String | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record.
let type = "type_example" // String | Returns only that type (any case), best first, with only that type's total. Leave it out to get all three types in one list, with a total for each. (optional)
let page = 987 // Int | Page number, starting at 1. Each page holds up to 100 contacts. (optional) (default to 1)

// Contact Details Lookup
ContactDetailsAPI.contactDetails(domainName: domainName, type: type, page: page) { (response, error) in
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
 **domainName** | **String** | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record. | 
 **type** | **String** | Returns only that type (any case), best first, with only that type&#39;s total. Leave it out to get all three types in one list, with a total for each. | [optional] 
 **page** | **Int** | Page number, starting at 1. Each page holds up to 100 contacts. | [optional] [default to 1]

### Return type

[**ContactDetailsResponse**](ContactDetailsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

