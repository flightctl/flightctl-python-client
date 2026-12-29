# FirmwareAttemptStatus

FirmwareAttemptStatus reports the current or most recent firmware attempt. An attempt canceled because newer desired firmware superseded it keeps its own identity; a cancellation is neither a successful nor a failed activation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identifier of the attempt. |
**rendered_version** | **str** | Rendered device version that the attempt applies. |
**spec_hash** | **str** | Hash of the firmware specification that the attempt applies. |
**retry_generation** | **int** | Retry generation that the attempt consumed. |
**updater** | [**FirmwareAttemptUpdater**](FirmwareAttemptUpdater.md) |  | [optional]
**phase** | [**FirmwareAttemptPhase**](FirmwareAttemptPhase.md) |  |
**started_at** | **datetime** | Time at which the attempt started. |
**updated_at** | **datetime** | Time at which the attempt status last changed. |
**changed** | **bool** | Whether the attempt has changed firmware or boot configuration on the device. |
**error** | [**FirmwareError**](FirmwareError.md) |  | [optional]
**cancellation_reason** | [**FirmwareCancellationReason**](FirmwareCancellationReason.md) |  | [optional]
**recovery** | [**List[FirmwareRecoveryAction]**](FirmwareRecoveryAction.md) | Recovery actions available to the operator. |

## Example

```python
from flightctl.models.firmware_attempt_status import FirmwareAttemptStatus

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareAttemptStatus from a JSON string
firmware_attempt_status_instance = FirmwareAttemptStatus.from_json(json)
# print the JSON string representation of the object
print(FirmwareAttemptStatus.to_json())

# convert the object into a dict
firmware_attempt_status_dict = firmware_attempt_status_instance.to_dict()
# create an instance of FirmwareAttemptStatus from a dict
firmware_attempt_status_from_dict = FirmwareAttemptStatus.from_dict(firmware_attempt_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
