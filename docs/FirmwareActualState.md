# FirmwareActualState

FirmwareActualState reports the firmware observed on the device. Values that cannot be observed are absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** | Observed firmware version. | [optional]
**raw_version** | **str** | Firmware version text as reported by the device firmware. | [optional]
**active** | **bool** | Whether an overlay has been verified active by its activation check. | [optional]

## Example

```python
from flightctl.models.firmware_actual_state import FirmwareActualState

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareActualState from a JSON string
firmware_actual_state_instance = FirmwareActualState.from_json(json)
# print the JSON string representation of the object
print(FirmwareActualState.to_json())

# convert the object into a dict
firmware_actual_state_dict = firmware_actual_state_instance.to_dict()
# create an instance of FirmwareActualState from a dict
firmware_actual_state_from_dict = FirmwareActualState.from_dict(firmware_actual_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
