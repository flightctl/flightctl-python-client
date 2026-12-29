# FirmwareStatus

FirmwareStatus reports firmware support on the device, the current or most recent firmware attempt and the observed state of each firmware component and overlay.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**observed_boot_time_ns** | **int** | Diagnostic monotonic nanoseconds since boot when the observation was collected. | [optional]
**support** | [**FirmwareSupportStatus**](FirmwareSupportStatus.md) |  | [optional]
**attempt** | [**FirmwareAttemptStatus**](FirmwareAttemptStatus.md) |  | [optional]
**components** | [**List[FirmwareComponentStatus]**](FirmwareComponentStatus.md) | Observed state of each firmware component and overlay. |
**observed_at** | **datetime** | Time at which the firmware status was observed. |
**boot_id** | **str** | Boot ID of the device when the firmware status was observed. |

## Example

```python
from flightctl.models.firmware_status import FirmwareStatus

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareStatus from a JSON string
firmware_status_instance = FirmwareStatus.from_json(json)
# print the JSON string representation of the object
print(FirmwareStatus.to_json())

# convert the object into a dict
firmware_status_dict = firmware_status_instance.to_dict()
# create an instance of FirmwareStatus from a dict
firmware_status_from_dict = FirmwareStatus.from_dict(firmware_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
