# FirmwareSupportStatus

FirmwareSupportStatus reports whether the agent can manage firmware on the device and which updater releases it can run. Agents report readiness even when no firmware is managed. Omission of support from a firmware status means eligibility is unknown.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_version** | **int** | Version of the firmware support contract that the agent reports. |
**supported** | **bool** | Whether firmware management is supported on the device. |
**acquisition_ready** | **bool** | Whether the current boot can run firmware acquisition under an approved acquisition profile. Requires support API version 2. This does not authorize apply. | [optional]
**profile** | **str** | Firmware profile detected for the device hardware, when known. | [optional]
**profile_revision** | **str** | Revision of the detected firmware profile, when known. | [optional]
**reason** | **str** | Reason firmware management is or is not supported. | [optional]
**updaters** | [**List[FirmwareSupportedUpdater]**](FirmwareSupportedUpdater.md) | Updater releases that the agent can run. |

## Example

```python
from flightctl.models.firmware_support_status import FirmwareSupportStatus

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareSupportStatus from a JSON string
firmware_support_status_instance = FirmwareSupportStatus.from_json(json)
# print the JSON string representation of the object
print(FirmwareSupportStatus.to_json())

# convert the object into a dict
firmware_support_status_dict = firmware_support_status_instance.to_dict()
# create an instance of FirmwareSupportStatus from a dict
firmware_support_status_from_dict = FirmwareSupportStatus.from_dict(firmware_support_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
