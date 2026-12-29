# flightctl.DeviceApi

All URIs are relative to */api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_device**](DeviceApi.md#create_device) | **POST** /devices |
[**decommission_device**](DeviceApi.md#decommission_device) | **PUT** /devices/{name}/decommission |
[**delete_device**](DeviceApi.md#delete_device) | **DELETE** /devices/{name} |
[**get_device**](DeviceApi.md#get_device) | **GET** /devices/{name} |
[**get_device_application_console**](DeviceApi.md#get_device_application_console) | **GET** /ws/v1/devices/{name}/applications/{appname}/console |
[**get_device_console**](DeviceApi.md#get_device_console) | **GET** /ws/v1/devices/{name}/console |
[**get_device_label_sync_provenance**](DeviceApi.md#get_device_label_sync_provenance) | **GET** /devices/{name}/labelsyncprovenance |
[**get_device_last_seen**](DeviceApi.md#get_device_last_seen) | **GET** /devices/{name}/lastseen |
[**get_device_logs**](DeviceApi.md#get_device_logs) | **GET** /devices/{name}/logs |
[**get_device_status**](DeviceApi.md#get_device_status) | **GET** /devices/{name}/status |
[**get_rendered_device**](DeviceApi.md#get_rendered_device) | **GET** /devices/{name}/rendered |
[**list_devices**](DeviceApi.md#list_devices) | **GET** /devices |
[**override_device_enrollment_credential**](DeviceApi.md#override_device_enrollment_credential) | **POST** /devices/{name}/enrollmentcredential/override |
[**override_device_enrollment_hook**](DeviceApi.md#override_device_enrollment_hook) | **POST** /devices/{name}/enrollmenthooks/override |
[**patch_device**](DeviceApi.md#patch_device) | **PATCH** /devices/{name} |
[**patch_device_status**](DeviceApi.md#patch_device_status) | **PATCH** /devices/{name}/status |
[**replace_device**](DeviceApi.md#replace_device) | **PUT** /devices/{name} |
[**replace_device_status**](DeviceApi.md#replace_device_status) | **PUT** /devices/{name}/status |
[**restart_device_application**](DeviceApi.md#restart_device_application) | **POST** /devices/{name}/applications/{appname}/actions/restart |
[**start_device_application**](DeviceApi.md#start_device_application) | **POST** /devices/{name}/applications/{appname}/actions/start |
[**stop_device_application**](DeviceApi.md#stop_device_application) | **POST** /devices/{name}/applications/{appname}/actions/stop |


# **create_device**
> Device create_device(device)

Create a Device resource.

### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    device = flightctl.Device() # Device |

    try:
        api_response = api_instance.create_device(device)
        print("The response of DeviceApi->create_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->create_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **device** | [**Device**](Device.md)|  |

### Return type

[**Device**](Device.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **decommission_device**
> Device decommission_device(name, device_decommission)

schedule the device to decommission

### Example


```python
import flightctl
from flightctl.models.device import Device
from flightctl.models.device_decommission import DeviceDecommission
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to decommission.
    device_decommission = flightctl.DeviceDecommission() # DeviceDecommission |

    try:
        api_response = api_instance.decommission_device(name, device_decommission)
        print("The response of DeviceApi->decommission_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->decommission_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to decommission. |
 **device_decommission** | [**DeviceDecommission**](DeviceDecommission.md)|  |

### Return type

[**Device**](Device.md)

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
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_device**
> Status delete_device(name)

Delete a Device resource.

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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to delete.

    try:
        api_response = api_instance.delete_device(name)
        print("The response of DeviceApi->delete_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->delete_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to delete. |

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
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device**
> Device get_device(name)

Get a Device resource.

### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to get.

    try:
        api_response = api_instance.get_device(name)
        print("The response of DeviceApi->get_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->get_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to get. |

### Return type

[**Device**](Device.md)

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
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_application_console**
> get_device_application_console(name, appname, console_type, force=force)

Open a WebSocket console session to an application running on the Device.

### Example


```python
import flightctl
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.
    appname = 'appname_example' # str | The name of the application to connect to.
    console_type = 'console_type_example' # str | The type of console session to open. \"serial\" opens a text terminal; \"vnc\" opens a VNC proxy tunnel.
    force = False # bool | If true, take over an already-active console session of the same type for this application instead of failing with a 409 Conflict. The replaced session is disconnected and told why. (optional) (default to False)

    try:
        api_instance.get_device_application_console(name, appname, console_type, force=force)
    except Exception as e:
        print("Exception when calling DeviceApi->get_device_application_console: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |
 **appname** | **str**| The name of the application to connect to. |
 **console_type** | **str**| The type of console session to open. \&quot;serial\&quot; opens a text terminal; \&quot;vnc\&quot; opens a VNC proxy tunnel. |
 **force** | **bool**| If true, take over an already-active console session of the same type for this application instead of failing with a 409 Conflict. The replaced session is disconnected and told why. | [optional] [default to False]

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**101** | Switching Protocols |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**504** | Gateway Timeout |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_console**
> get_device_console(name)

Open a WebSocket console session to the Device.

### Example


```python
import flightctl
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.

    try:
        api_instance.get_device_console(name)
    except Exception as e:
        print("Exception when calling DeviceApi->get_device_console: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**101** | Switching Protocols |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**504** | Gateway Timeout |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_label_sync_provenance**
> LabelSyncProvenanceList get_device_label_sync_provenance(name)

Get current LabelSyncMapping ownership for a Device. Return only keys with current DeviceLabel ownership by active mappings, sorted by key. An existing Device with no currently owned keys returns an empty items array. Label values are not returned.

### Example


```python
import flightctl
from flightctl.models.label_sync_provenance_list import LabelSyncProvenanceList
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.

    try:
        api_response = api_instance.get_device_label_sync_provenance(name)
        print("The response of DeviceApi->get_device_label_sync_provenance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->get_device_label_sync_provenance: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |

### Return type

[**LabelSyncProvenanceList**](LabelSyncProvenanceList.md)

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
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_last_seen**
> DeviceLastSeen get_device_last_seen(name)

Get the last seen timestamp of the Device resource.

### Example


```python
import flightctl
from flightctl.models.device_last_seen import DeviceLastSeen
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to get the last seen timestamp for.

    try:
        api_response = api_instance.get_device_last_seen(name)
        print("The response of DeviceApi->get_device_last_seen:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->get_device_last_seen: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to get the last seen timestamp for. |

### Return type

[**DeviceLastSeen**](DeviceLastSeen.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**204** | No Content |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_logs**
> bytearray get_device_logs(name, source, units=units, priority=priority, boot=boot, path=path, follow=follow, tail_lines=tail_lines, line_offset=line_offset, since_seconds=since_seconds, since_time=since_time, until_time=until_time)

Retrieve logs from the Device. The request is served by the Device's agent over the agent API and requires the devices/logs permission, which is independent of devices/console.

The response body is newline-delimited JSON: one DeviceLogRecord object per line, with log content JSON-escaped so that embedded newlines do not break the framing. The response header is withheld until the agent's first message arrives, so a failure detected before any content has been sent is reported as an HTTP error status with a Status body. Once content has been sent the status is committed to 200, and a later failure is reported in band as a final DeviceLogRecord carrying a status.

A valid source with no matching content is a success, not an error: the response is 200 with a single record whose content is the empty string.

### Example


```python
import flightctl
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to get logs for.
    source = 'source_example' # str | Which log source to read. The journal source accepts the units, priority, boot, sinceSeconds, sinceTime and untilTime parameters and rejects path; the file source accepts path and rejects the others.
    units = ['units_example'] # List[str] | Systemd unit names, or patterns using the '*' and '?' wildcards, to filter journal entries by. Supply one repeated units parameter per pattern. Character classes are not supported: '[' and ']' are outside the accepted charset and are rejected. Permitted only when source is journal. (optional)
    priority = 'priority_example' # str | Lowest syslog severity to return. Entries of this severity and every more severe one are included. One of emergency, alert, critical, error, warning, notice, info or debug. Permitted only when source is journal. (optional)
    boot = 'boot_example' # str | Which boot to read the journal from. 'previous' returns data only on a Device whose journal persists across reboots; where it does not, the request fails with reason BootUnavailable. Permitted only when source is journal. (optional)
    path = 'path_example' # str | Absolute path of the file to read. Must resolve within /var/log after lexical cleaning, with no '..' segment, no trailing '/' and no NUL byte, and must be at most 4096 bytes. Required when source is file, and rejected when source is journal. The length bound is stated here rather than as a schema facet so that every way a supplied path can be refused carries the same reason, SourceNotPermitted, decided together with the traversal and root checks; a schema facet would be reported ahead of them as a generic bad request instead. An omitted or empty path is an incomplete request and is reported as InvalidParameters. (optional)
    follow = False # bool | Stream new log content as it is produced instead of returning a finite snapshot. Cannot be combined with lineOffset, because a live stream has no end to count back from. (optional) (default to False)
    tail_lines = 56 # int | Maximum number of rendered logical content lines to return, counted from the end of the filtered result. For the journal source one entry may render as several lines, so this counts lines and not entries. When omitted the whole result is returned, subject to the service line cap. (optional)
    line_offset = 56 # int | Offset in rendered logical content lines. With tailLines it is measured from the end of the result, so the window is the tailLines lines ending at that offset; without tailLines it is measured from the head, skipping that many lines. An offset at or beyond the end of the result is an empty success. Pages are evaluated independently, with no cursor or snapshot anchor. (optional)
    since_seconds = 56 # int | Return only entries from the last N seconds. Mutually exclusive with sinceTime. Permitted only when source is journal. (optional)
    since_time = 'since_time_example' # str | Inclusive lower bound on entry timestamps, as an RFC 3339 instant. Mutually exclusive with sinceSeconds. Permitted only when source is journal. (optional)
    until_time = 'until_time_example' # str | Inclusive upper bound on entry timestamps, as an RFC 3339 instant. Permitted only when source is journal. (optional)

    try:
        api_response = api_instance.get_device_logs(name, source, units=units, priority=priority, boot=boot, path=path, follow=follow, tail_lines=tail_lines, line_offset=line_offset, since_seconds=since_seconds, since_time=since_time, until_time=until_time)
        print("The response of DeviceApi->get_device_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->get_device_logs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to get logs for. |
 **source** | **str**| Which log source to read. The journal source accepts the units, priority, boot, sinceSeconds, sinceTime and untilTime parameters and rejects path; the file source accepts path and rejects the others. |
 **units** | [**List[str]**](str.md)| Systemd unit names, or patterns using the &#39;*&#39; and &#39;?&#39; wildcards, to filter journal entries by. Supply one repeated units parameter per pattern. Character classes are not supported: &#39;[&#39; and &#39;]&#39; are outside the accepted charset and are rejected. Permitted only when source is journal. | [optional]
 **priority** | **str**| Lowest syslog severity to return. Entries of this severity and every more severe one are included. One of emergency, alert, critical, error, warning, notice, info or debug. Permitted only when source is journal. | [optional]
 **boot** | **str**| Which boot to read the journal from. &#39;previous&#39; returns data only on a Device whose journal persists across reboots; where it does not, the request fails with reason BootUnavailable. Permitted only when source is journal. | [optional]
 **path** | **str**| Absolute path of the file to read. Must resolve within /var/log after lexical cleaning, with no &#39;..&#39; segment, no trailing &#39;/&#39; and no NUL byte, and must be at most 4096 bytes. Required when source is file, and rejected when source is journal. The length bound is stated here rather than as a schema facet so that every way a supplied path can be refused carries the same reason, SourceNotPermitted, decided together with the traversal and root checks; a schema facet would be reported ahead of them as a generic bad request instead. An omitted or empty path is an incomplete request and is reported as InvalidParameters. | [optional]
 **follow** | **bool**| Stream new log content as it is produced instead of returning a finite snapshot. Cannot be combined with lineOffset, because a live stream has no end to count back from. | [optional] [default to False]
 **tail_lines** | **int**| Maximum number of rendered logical content lines to return, counted from the end of the filtered result. For the journal source one entry may render as several lines, so this counts lines and not entries. When omitted the whole result is returned, subject to the service line cap. | [optional]
 **line_offset** | **int**| Offset in rendered logical content lines. With tailLines it is measured from the end of the result, so the window is the tailLines lines ending at that offset; without tailLines it is measured from the head, skipping that many lines. An offset at or beyond the end of the result is an empty success. Pages are evaluated independently, with no cursor or snapshot anchor. | [optional]
 **since_seconds** | **int**| Return only entries from the last N seconds. Mutually exclusive with sinceTime. Permitted only when source is journal. | [optional]
 **since_time** | **str**| Inclusive lower bound on entry timestamps, as an RFC 3339 instant. Mutually exclusive with sinceSeconds. Permitted only when source is journal. | [optional]
 **until_time** | **str**| Inclusive upper bound on entry timestamps, as an RFC 3339 instant. Permitted only when source is journal. | [optional]

### Return type

**bytearray**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/jsonl, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK. The body is a stream of newline-delimited JSON, written as the records are produced. Each line is one DeviceLogRecord, described by the DeviceLogRecord schema component; the body as a whole is a sequence of them rather than a single record, so it is described here as an opaque stream. |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**413** | Content Too Large |  -  |
**422** | Unprocessable Content |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**501** | Not Implemented |  -  |
**502** | Bad Gateway |  -  |
**503** | Service Unavailable |  -  |
**504** | Gateway Timeout |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_status**
> Device get_device_status(name)

Get the status of a Device resource.

### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to get.

    try:
        api_response = api_instance.get_device_status(name)
        print("The response of DeviceApi->get_device_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->get_device_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to get. |

### Return type

[**Device**](Device.md)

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
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_rendered_device**
> Device get_rendered_device(name, known_rendered_version=known_rendered_version)

Get the rendered device.

### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to get the rendered device specification for.
    known_rendered_version = 'known_rendered_version_example' # str | The last known renderedVersion. (optional)

    try:
        api_response = api_instance.get_rendered_device(name, known_rendered_version=known_rendered_version)
        print("The response of DeviceApi->get_rendered_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->get_rendered_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to get the rendered device specification for. |
 **known_rendered_version** | **str**| The last known renderedVersion. | [optional]

### Return type

[**Device**](Device.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**202** | Console state update without a rendered-spec revision. |  -  |
**204** | No Content |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_devices**
> DeviceList list_devices(var_continue=var_continue, label_selector=label_selector, field_selector=field_selector, limit=limit, summary_only=summary_only, cve_id=cve_id)

List Device resources.

### Example


```python
import flightctl
from flightctl.models.device_list import DeviceList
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
    api_instance = flightctl.DeviceApi(api_client)
    var_continue = 'var_continue_example' # str | An optional parameter to query more results from the server. The value of the paramter must match the value of the 'continue' field in the previous list response. (optional)
    label_selector = 'label_selector_example' # str | A selector to restrict the list of returned objects by their labels. Defaults to everything. (optional)
    field_selector = 'field_selector_example' # str | A selector to restrict the list of returned devices by their fields. The query-only status.updateStage field accepts equality or an in set with Downloading, Staged, Applying, Rebooting, RollingBack, or Unavailable. It selects the active stage before pagination; devices disconnected beyond the timeout are excluded even if their last reported status and condition match. Rebooting requires the agent's rebootDirectionSupported capability. status.updated.status=Updating continues to select all updating devices. (optional)
    limit = 56 # int | The maximum number of results returned in the list response. The server will set the 'continue' field in the list response if more results exist. The continue value may then be specified as parameter in a subsequent query. (optional)
    summary_only = True # bool | A boolean flag to include only a summary of the devices. When set to true, the response will contain only the summary information. Only the 'owner' and 'labelSelector' parameters are supported when 'summaryOnly' is true. (optional)
    cve_id = 'cve_id_example' # str | Filter devices by CVE ID. Only returns devices whose OS image digest has the specified vulnerability. Must be a MITRE-style identifier (CVE-YYYY-sequence, e.g. CVE-2024-12345). (optional)

    try:
        api_response = api_instance.list_devices(var_continue=var_continue, label_selector=label_selector, field_selector=field_selector, limit=limit, summary_only=summary_only, cve_id=cve_id)
        print("The response of DeviceApi->list_devices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->list_devices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **var_continue** | **str**| An optional parameter to query more results from the server. The value of the paramter must match the value of the &#39;continue&#39; field in the previous list response. | [optional]
 **label_selector** | **str**| A selector to restrict the list of returned objects by their labels. Defaults to everything. | [optional]
 **field_selector** | **str**| A selector to restrict the list of returned devices by their fields. The query-only status.updateStage field accepts equality or an in set with Downloading, Staged, Applying, Rebooting, RollingBack, or Unavailable. It selects the active stage before pagination; devices disconnected beyond the timeout are excluded even if their last reported status and condition match. Rebooting requires the agent&#39;s rebootDirectionSupported capability. status.updated.status&#x3D;Updating continues to select all updating devices. | [optional]
 **limit** | **int**| The maximum number of results returned in the list response. The server will set the &#39;continue&#39; field in the list response if more results exist. The continue value may then be specified as parameter in a subsequent query. | [optional]
 **summary_only** | **bool**| A boolean flag to include only a summary of the devices. When set to true, the response will contain only the summary information. Only the &#39;owner&#39; and &#39;labelSelector&#39; parameters are supported when &#39;summaryOnly&#39; is true. | [optional]
 **cve_id** | **str**| Filter devices by CVE ID. Only returns devices whose OS image digest has the specified vulnerability. Must be a MITRE-style identifier (CVE-YYYY-sequence, e.g. CVE-2024-12345). | [optional]

### Return type

[**DeviceList**](DeviceList.md)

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
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **override_device_enrollment_credential**
> Device override_device_enrollment_credential(name, device_enrollment_credential_override_request)

Dismiss the revoked enrollment credential flag on one device and record the administrator's reason.

### Example


```python
import flightctl
from flightctl.models.device import Device
from flightctl.models.device_enrollment_credential_override_request import DeviceEnrollmentCredentialOverrideRequest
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.
    device_enrollment_credential_override_request = flightctl.DeviceEnrollmentCredentialOverrideRequest() # DeviceEnrollmentCredentialOverrideRequest |

    try:
        api_response = api_instance.override_device_enrollment_credential(name, device_enrollment_credential_override_request)
        print("The response of DeviceApi->override_device_enrollment_credential:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->override_device_enrollment_credential: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |
 **device_enrollment_credential_override_request** | [**DeviceEnrollmentCredentialOverrideRequest**](DeviceEnrollmentCredentialOverrideRequest.md)|  |

### Return type

[**Device**](Device.md)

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
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **override_device_enrollment_hook**
> Device override_device_enrollment_hook(name)

Manually override a failed enrollment hook condition. Only admin and operator roles may perform this action. Sets the EnrollmentHooks condition to True with reason ManualOverride, clearing the Failed state and unblocking fleet match and rendered GET. Does NOT re-approve, rotate management cert, or re-run notify.


### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.

    try:
        api_response = api_instance.override_device_enrollment_hook(name)
        print("The response of DeviceApi->override_device_enrollment_hook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->override_device_enrollment_hook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |

### Return type

[**Device**](Device.md)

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
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_device**
> Device patch_device(name, patch_request_inner)

Patch a Device resource.

### Example


```python
import flightctl
from flightctl.models.device import Device
from flightctl.models.patch_request_inner import PatchRequestInner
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to patch.
    patch_request_inner = [flightctl.PatchRequestInner()] # List[PatchRequestInner] |

    try:
        api_response = api_instance.patch_device(name, patch_request_inner)
        print("The response of DeviceApi->patch_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->patch_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to patch. |
 **patch_request_inner** | [**List[PatchRequestInner]**](PatchRequestInner.md)|  |

### Return type

[**Device**](Device.md)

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
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_device_status**
> Device patch_device_status(name, patch_request_inner)

Patch the status of a Device resource.

### Example


```python
import flightctl
from flightctl.models.device import Device
from flightctl.models.patch_request_inner import PatchRequestInner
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to patch.
    patch_request_inner = [flightctl.PatchRequestInner()] # List[PatchRequestInner] |

    try:
        api_response = api_instance.patch_device_status(name, patch_request_inner)
        print("The response of DeviceApi->patch_device_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->patch_device_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to patch. |
 **patch_request_inner** | [**List[PatchRequestInner]**](PatchRequestInner.md)|  |

### Return type

[**Device**](Device.md)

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
**409** | Stale status version (StaleStatusVersion) or enrollment hook transition conflict (EnrollmentHookTransitionConflict) |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **replace_device**
> Device replace_device(name, device)

Update a Device resource.

### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to update.
    device = flightctl.Device() # Device |

    try:
        api_response = api_instance.replace_device(name, device)
        print("The response of DeviceApi->replace_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->replace_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to update. |
 **device** | [**Device**](Device.md)|  |

### Return type

[**Device**](Device.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**201** | Created |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **replace_device_status**
> Device replace_device_status(name, device)

Update the status of a Device resource.

### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource to update.
    device = flightctl.Device() # Device |

    try:
        api_response = api_instance.replace_device_status(name, device)
        print("The response of DeviceApi->replace_device_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->replace_device_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource to update. |
 **device** | [**Device**](Device.md)|  |

### Return type

[**Device**](Device.md)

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
**409** | Stale status version (StaleStatusVersion) or enrollment hook transition conflict (EnrollmentHookTransitionConflict) |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restart_device_application**
> Device restart_device_application(name, appname)

Restart an application on this device. Sets a device-level restartGeneration override (independent of the application's declarative spec, fleet template or standalone device); the control plane computes the next generation, and the agent restarts the application using the type-appropriate restart operation when it observes the change. The override is applied on top of the rendered application spec at render time and survives fleet template rollouts, since it is never stored as part of the device's spec. Only meaningful while the application's desired state is "running".


### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.
    appname = 'appname_example' # str | The name of the application, as defined in the device's rendered application spec.

    try:
        api_response = api_instance.restart_device_application(name, appname)
        print("The response of DeviceApi->restart_device_application:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->restart_device_application: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |
 **appname** | **str**| The name of the application, as defined in the device&#39;s rendered application spec. |

### Return type

[**Device**](Device.md)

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
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_device_application**
> Device start_device_application(name, appname)

Start an application on this device. Sets a device-level lifecycle override (independent of the application's declarative spec, fleet template or standalone device) that is applied on top of the rendered application spec at render time and survives fleet template rollouts, since it is never stored as part of the device's spec. If the application is also owned by a fleet with its own stop/start default for this application, whichever of the two actions was issued most recently takes effect.


### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.
    appname = 'appname_example' # str | The name of the application, as defined in the device's rendered application spec.

    try:
        api_response = api_instance.start_device_application(name, appname)
        print("The response of DeviceApi->start_device_application:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->start_device_application: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |
 **appname** | **str**| The name of the application, as defined in the device&#39;s rendered application spec. |

### Return type

[**Device**](Device.md)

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
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stop_device_application**
> Device stop_device_application(name, appname)

Stop an application on this device. Sets a device-level lifecycle override (independent of the application's declarative spec, fleet template or standalone device) that is applied on top of the rendered application spec at render time and survives fleet template rollouts, since it is never stored as part of the device's spec.


### Example


```python
import flightctl
from flightctl.models.device import Device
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
    api_instance = flightctl.DeviceApi(api_client)
    name = 'name_example' # str | The name of the Device resource.
    appname = 'appname_example' # str | The name of the application, as defined in the device's rendered application spec.

    try:
        api_response = api_instance.stop_device_application(name, appname)
        print("The response of DeviceApi->stop_device_application:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceApi->stop_device_application: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| The name of the Device resource. |
 **appname** | **str**| The name of the application, as defined in the device&#39;s rendered application spec. |

### Return type

[**Device**](Device.md)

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
**409** | Conflict |  -  |
**429** | Too Many Requests |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
