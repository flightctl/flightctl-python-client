# DeviceLogSession

DeviceLogSession names one pending log retrieval the Device's agent should answer. It carries nothing but an opaque single-use session ID and the instant after which that ID is no longer accepted: the query itself is handed to the agent over the authenticated agent API once the agent has proved which Device it is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**session_id** | **str** | The opaque single-use identifier of the log session. |
**expires_at** | **datetime** | The instant after which the session ID is no longer accepted. |

## Example

```python
from flightctl.models.device_log_session import DeviceLogSession

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceLogSession from a JSON string
device_log_session_instance = DeviceLogSession.from_json(json)
# print the JSON string representation of the object
print(DeviceLogSession.to_json())

# convert the object into a dict
device_log_session_dict = device_log_session_instance.to_dict()
# create an instance of DeviceLogSession from a dict
device_log_session_from_dict = DeviceLogSession.from_dict(device_log_session_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
