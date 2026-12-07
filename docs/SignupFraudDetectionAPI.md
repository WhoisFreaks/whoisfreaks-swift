# SignupFraudDetectionAPI

All URIs are relative to *https://api.whoisfreaks.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**signupFraudCheck**](SignupFraudDetectionAPI.md#signupfraudcheck) | **POST** /v1.0/signup/fraud | Signup Fraud Check


# **signupFraudCheck**
```swift
    open class func signupFraudCheck(signupFraudRequest: SignupFraudRequest, completion: @escaping (_ data: SignupFraudResponse?, _ error: Error?) -> Void)
```

Signup Fraud Check

Send the email address from your signup form, and optionally the signup IP and the country the user gave, and get back one decision (allow, review or block), a risk score from 0 to 100 and the reasons behind it. The mailbox, the email's domain (WHOIS, DNS and Domain Reputation) and the IP (IP Reputation) are checked in parallel; the answer comes within 5 seconds, or 15 seconds with deep_search. If one check is slow or fails, the API still answers 200 with a verdict from the checks that completed. Emails and IPs are not stored or logged.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import WhoisFreaks

let signupFraudRequest = SignupFraudRequest(email: "email_example", ip: "ip_example", country: "country_example", deepSearch: false) // SignupFraudRequest | 

// Signup Fraud Check
SignupFraudDetectionAPI.signupFraudCheck(signupFraudRequest: signupFraudRequest) { (response, error) in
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
 **signupFraudRequest** | [**SignupFraudRequest**](SignupFraudRequest.md) |  | 

### Return type

[**SignupFraudResponse**](SignupFraudResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

