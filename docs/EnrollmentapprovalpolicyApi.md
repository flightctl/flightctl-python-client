# flightctl.EnrollmentapprovalpolicyApi

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_enrollment_approval_policy**](EnrollmentapprovalpolicyApi.md#create_enrollment_approval_policy) | **POST** /enrollmentapprovalpolicies |
[**delete_enrollment_approval_policy**](EnrollmentapprovalpolicyApi.md#delete_enrollment_approval_policy) | **DELETE** /enrollmentapprovalpolicies/{name} |
[**get_enrollment_approval_policy**](EnrollmentapprovalpolicyApi.md#get_enrollment_approval_policy) | **GET** /enrollmentapprovalpolicies/{name} |
[**list_enrollment_approval_policies**](EnrollmentapprovalpolicyApi.md#list_enrollment_approval_policies) | **GET** /enrollmentapprovalpolicies |
[**patch_enrollment_approval_policy**](EnrollmentapprovalpolicyApi.md#patch_enrollment_approval_policy) | **PATCH** /enrollmentapprovalpolicies/{name} |
[**replace_enrollment_approval_policy**](EnrollmentapprovalpolicyApi.md#replace_enrollment_approval_policy) | **PUT** /enrollmentapprovalpolicies/{name} |


# **create_enrollment_approval_policy**
> EnrollmentApprovalPolicy create_enrollment_approval_policy(enrollment_approval_policy)

Create an EnrollmentApprovalPolicy resource. Creating an enabled policy requires a valid enrollment credential and expression validation.

### Example


```python
import flightctl
from flightctl.models.enrollment_approval_policy import EnrollmentApprovalPolicy
from flightctl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = flightctl.Configuration(
    host = "/api/v1"
)


# Enter a context with an instance of the API client
with flightctl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flightctl.EnrollmentapprovalpolicyApi(api_client)
    enrollment_approval_policy = flightctl.EnrollmentApprovalPolicy() # EnrollmentApprovalPolicy |

    try:
        api_response = api_instance.create_enrollment_approval_policy(enrollment_approval_policy)
        print("The response of EnrollmentapprovalpolicyApi->create_enrollment_approval_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrollmentapprovalpolicyApi->create_enrollment_approval_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **enrollment_approval_policy** | [**EnrollmentApprovalPolicy**](EnrollmentApprovalPolicy.md)|  |

### Return type

[**EnrollmentApprovalPolicy**](EnrollmentApprovalPolicy.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad Request. An unknown enrollment credential returns InvalidPolicy for spec.certificateName. |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_enrollment_approval_policy**
> Status delete_enrollment_approval_policy(name)

Delete an EnrollmentApprovalPolicy resource. The server retains its name, credential binding, and lifetime enrollment count.

### Example


```python
import flightctl
from flightctl.models.status import Status
from flightctl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = flightctl.Configuration(
    host = "/api/v1"
)


# Enter a context with an instance of the API client
with flightctl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flightctl.EnrollmentapprovalpolicyApi(api_client)
    name = 'name_example' # str | The name of the EnrollmentApprovalPolicy resource to delete.

    try:
        api_response = api_instance.delete_enrollment_approval_policy(name)
        print("The response of EnrollmentapprovalpolicyApi->delete_enrollment_approval_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrollmentapprovalpolicyApi->delete_enrollment_approval_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the EnrollmentApprovalPolicy resource to delete. |

### Return type

[**Status**](Status.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | The credential binding conflicts with the policy being deleted. |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_enrollment_approval_policy**
> EnrollmentApprovalPolicy get_enrollment_approval_policy(name)

Get an EnrollmentApprovalPolicy resource.

### Example


```python
import flightctl
from flightctl.models.enrollment_approval_policy import EnrollmentApprovalPolicy
from flightctl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = flightctl.Configuration(
    host = "/api/v1"
)


# Enter a context with an instance of the API client
with flightctl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flightctl.EnrollmentapprovalpolicyApi(api_client)
    name = 'name_example' # str | The name of the EnrollmentApprovalPolicy resource to get.

    try:
        api_response = api_instance.get_enrollment_approval_policy(name)
        print("The response of EnrollmentapprovalpolicyApi->get_enrollment_approval_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrollmentapprovalpolicyApi->get_enrollment_approval_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the EnrollmentApprovalPolicy resource to get. |

### Return type

[**EnrollmentApprovalPolicy**](EnrollmentApprovalPolicy.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_enrollment_approval_policies**
> EnrollmentApprovalPolicyList list_enrollment_approval_policies(var_continue=var_continue, label_selector=label_selector, field_selector=field_selector, limit=limit)

List EnrollmentApprovalPolicy resources.

### Example


```python
import flightctl
from flightctl.models.enrollment_approval_policy_list import EnrollmentApprovalPolicyList
from flightctl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = flightctl.Configuration(
    host = "/api/v1"
)


# Enter a context with an instance of the API client
with flightctl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flightctl.EnrollmentapprovalpolicyApi(api_client)
    var_continue = 'var_continue_example' # str | An optional parameter to query more results from the server. The value of the paramter must match the value of the 'continue' field in the previous list response. (optional)
    label_selector = 'label_selector_example' # str | A selector to restrict the list of returned objects by their labels. Defaults to everything. (optional)
    field_selector = 'field_selector_example' # str | A selector to restrict the list of returned objects by their fields, supporting operators like '=', '==', and '!=' (e.g., \"key1=value1,key2!=value2\"). (optional)
    limit = 56 # int | The maximum number of results returned in the list response. The server will set the 'continue' field in the list response if more results exist. The continue value may then be specified as parameter in a subsequent query. (optional)

    try:
        api_response = api_instance.list_enrollment_approval_policies(var_continue=var_continue, label_selector=label_selector, field_selector=field_selector, limit=limit)
        print("The response of EnrollmentapprovalpolicyApi->list_enrollment_approval_policies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrollmentapprovalpolicyApi->list_enrollment_approval_policies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_continue** | **str**| An optional parameter to query more results from the server. The value of the paramter must match the value of the &#39;continue&#39; field in the previous list response. | [optional]
 **label_selector** | **str**| A selector to restrict the list of returned objects by their labels. Defaults to everything. | [optional]
 **field_selector** | **str**| A selector to restrict the list of returned objects by their fields, supporting operators like &#39;&#x3D;&#39;, &#39;&#x3D;&#x3D;&#39;, and &#39;!&#x3D;&#39; (e.g., \&quot;key1&#x3D;value1,key2!&#x3D;value2\&quot;). | [optional]
 **limit** | **int**| The maximum number of results returned in the list response. The server will set the &#39;continue&#39; field in the list response if more results exist. The continue value may then be specified as parameter in a subsequent query. | [optional]

### Return type

[**EnrollmentApprovalPolicyList**](EnrollmentApprovalPolicyList.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_enrollment_approval_policy**
> EnrollmentApprovalPolicy patch_enrollment_approval_policy(name, enrollment_approval_policy_patch_request_inner)

Patch an existing EnrollmentApprovalPolicy. Include exactly one test operation on /metadata/resourceVersion with the current value as a string.

### Example


```python
import flightctl
from flightctl.models.enrollment_approval_policy import EnrollmentApprovalPolicy
from flightctl.models.enrollment_approval_policy_patch_request_inner import EnrollmentApprovalPolicyPatchRequestInner
from flightctl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = flightctl.Configuration(
    host = "/api/v1"
)


# Enter a context with an instance of the API client
with flightctl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flightctl.EnrollmentapprovalpolicyApi(api_client)
    name = 'name_example' # str | The name of the EnrollmentApprovalPolicy resource to patch.
    enrollment_approval_policy_patch_request_inner = [flightctl.EnrollmentApprovalPolicyPatchRequestInner()] # List[EnrollmentApprovalPolicyPatchRequestInner] |

    try:
        api_response = api_instance.patch_enrollment_approval_policy(name, enrollment_approval_policy_patch_request_inner)
        print("The response of EnrollmentapprovalpolicyApi->patch_enrollment_approval_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrollmentapprovalpolicyApi->patch_enrollment_approval_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the EnrollmentApprovalPolicy resource to patch. |
 **enrollment_approval_policy_patch_request_inner** | [**List[EnrollmentApprovalPolicyPatchRequestInner]**](EnrollmentApprovalPolicyPatchRequestInner.md)|  |

### Return type

[**EnrollmentApprovalPolicy**](EnrollmentApprovalPolicy.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json-patch+json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Missing or stale resource version test, or a change to the immutable credential binding. |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **replace_enrollment_approval_policy**
> EnrollmentApprovalPolicy replace_enrollment_approval_policy(name, enrollment_approval_policy)

Replace an existing EnrollmentApprovalPolicy. Supply the current metadata.resourceVersion in the request body.

### Example


```python
import flightctl
from flightctl.models.enrollment_approval_policy import EnrollmentApprovalPolicy
from flightctl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to /api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = flightctl.Configuration(
    host = "/api/v1"
)


# Enter a context with an instance of the API client
with flightctl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = flightctl.EnrollmentapprovalpolicyApi(api_client)
    name = 'name_example' # str | The name of the EnrollmentApprovalPolicy resource to update.
    enrollment_approval_policy = flightctl.EnrollmentApprovalPolicy() # EnrollmentApprovalPolicy |

    try:
        api_response = api_instance.replace_enrollment_approval_policy(name, enrollment_approval_policy)
        print("The response of EnrollmentapprovalpolicyApi->replace_enrollment_approval_policy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EnrollmentapprovalpolicyApi->replace_enrollment_approval_policy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the EnrollmentApprovalPolicy resource to update. |
 **enrollment_approval_policy** | [**EnrollmentApprovalPolicy**](EnrollmentApprovalPolicy.md)|  |

### Return type

[**EnrollmentApprovalPolicy**](EnrollmentApprovalPolicy.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Missing or stale resource version, or a change to the immutable credential binding. |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
