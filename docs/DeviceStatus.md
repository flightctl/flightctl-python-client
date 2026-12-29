# DeviceStatus

DeviceStatus represents information about the status of a device. Status may trail the actual state of a device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_status_version** | **int** | Monotonic agent-owned version of the device status. The agent increments it for every status write, and the service rejects a write whose version is not greater than the stored one. Agents that predate the field omit it. | [optional]
**conditions** | [**List[Condition]**](Condition.md) | Conditions represent the observations of a the current state of a device. |
**system_info** | [**DeviceSystemInfo**](DeviceSystemInfo.md) |  |
**systemd** | [**List[SystemdUnitStatus]**](SystemdUnitStatus.md) | List of systemd unit statuses. | [optional]
**applications** | [**List[DeviceApplicationStatus]**](DeviceApplicationStatus.md) | List of device application statuses. |
**applications_summary** | [**DeviceApplicationsSummaryStatus**](DeviceApplicationsSummaryStatus.md) |  |
**resources** | [**DeviceResourceStatus**](DeviceResourceStatus.md) |  |
**integrity** | [**DeviceIntegrityStatus**](DeviceIntegrityStatus.md) |  |
**config** | [**DeviceConfigStatus**](DeviceConfigStatus.md) |  |
**os** | [**DeviceOsStatus**](DeviceOsStatus.md) |  |
**updated** | [**DeviceUpdatedStatus**](DeviceUpdatedStatus.md) |  |
**update_context** | [**DeviceUpdateContext**](DeviceUpdateContext.md) |  | [optional]
**summary** | [**DeviceSummaryStatus**](DeviceSummaryStatus.md) |  |
**last_seen** | **datetime** | The last time the device was seen by the service (NOTE: this property is not returned by the API). | [optional]
**lifecycle** | [**DeviceLifecycleStatus**](DeviceLifecycleStatus.md) |  |
**dependency_sync** | [**DependencySyncStatus**](DependencySyncStatus.md) |  | [optional]
**capabilities** | [**DeviceCapabilities**](DeviceCapabilities.md) |  | [optional]
**delta_generation** | [**DeltaGenerationStatus**](DeltaGenerationStatus.md) |  | [optional]
**enrollment_credential** | [**DeviceEnrollmentCredentialStatus**](DeviceEnrollmentCredentialStatus.md) |  | [optional]
**enrollment_hooks** | [**DeviceEnrollmentHooksStatus**](DeviceEnrollmentHooksStatus.md) |  | [optional]
**system_info_status** | [**DeviceSystemInfoStatus**](DeviceSystemInfoStatus.md) |  | [optional]
**firmware** | [**FirmwareStatus**](FirmwareStatus.md) |  | [optional]

## Example

```python
from flightctl.models.device_status import DeviceStatus

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceStatus from a JSON string
device_status_instance = DeviceStatus.from_json(json)
# print the JSON string representation of the object
print(DeviceStatus.to_json())

# convert the object into a dict
device_status_dict = device_status_instance.to_dict()
# create an instance of DeviceStatus from a dict
device_status_from_dict = DeviceStatus.from_dict(device_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
