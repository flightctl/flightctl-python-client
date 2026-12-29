# FirmwareError

FirmwareError describes a firmware failure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Machine-readable reason for the failure. ResourceLimitExceeded is the reason for every failure caused by exceeding a resource budget of the updater release, and such an error must name the budget in exceededBudget. |
**message** | **str** | Human-readable description of the failure. |
**retryable** | **bool** | Whether the agent retries preparation automatically. It does not permit retrying activation. |
**component** | **str** | Name of the affected firmware component or overlay, when known. | [optional]
**phase** | [**FirmwareAttemptPhase**](FirmwareAttemptPhase.md) |  | [optional]
**exceeded_budget** | **str** | Name of the resource budget that a ResourceLimitExceeded failure exceeded. It is required when the reason is ResourceLimitExceeded and must be absent for every other reason. The updater release defines the valid budget names. | [optional]

## Example

```python
from flightctl.models.firmware_error import FirmwareError

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareError from a JSON string
firmware_error_instance = FirmwareError.from_json(json)
# print the JSON string representation of the object
print(FirmwareError.to_json())

# convert the object into a dict
firmware_error_dict = firmware_error_instance.to_dict()
# create an instance of FirmwareError from a dict
firmware_error_from_dict = FirmwareError.from_dict(firmware_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
