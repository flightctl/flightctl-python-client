# FirmwareRecoveryAction

FirmwareRecoveryAction describes an operator action that recovers from a firmware failure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Identifier of the recovery action. |
**message** | **str** | Description of the recovery action. |
**documentation_url** | **str** | Link to documentation for the recovery action. | [optional]
**requires_physical_access** | **bool** | Whether the recovery action requires physical access to the device. |

## Example

```python
from flightctl.models.firmware_recovery_action import FirmwareRecoveryAction

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareRecoveryAction from a JSON string
firmware_recovery_action_instance = FirmwareRecoveryAction.from_json(json)
# print the JSON string representation of the object
print(FirmwareRecoveryAction.to_json())

# convert the object into a dict
firmware_recovery_action_dict = firmware_recovery_action_instance.to_dict()
# create an instance of FirmwareRecoveryAction from a dict
firmware_recovery_action_from_dict = FirmwareRecoveryAction.from_dict(firmware_recovery_action_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
