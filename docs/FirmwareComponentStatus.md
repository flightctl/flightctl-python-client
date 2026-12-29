# FirmwareComponentStatus

FirmwareComponentStatus reports the selected and the observed state of one firmware component or overlay. Selected and observed values are reported separately, and an observed value that is not known is absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the firmware component or overlay. |
**type** | [**FirmwareComponentType**](FirmwareComponentType.md) |  |
**managed** | **bool** | Whether the firmware specification manages the component. |
**state** | [**FirmwareComponentState**](FirmwareComponentState.md) |  |
**selected** | [**FirmwareSelectedArtifact**](FirmwareSelectedArtifact.md) |  | [optional]
**actual** | [**FirmwareActualState**](FirmwareActualState.md) |  | [optional]
**observation** | [**FirmwareObservation**](FirmwareObservation.md) |  | [optional]
**observed_at** | **datetime** | Time at which the component was observed. |
**boot_id** | **str** | Boot ID of the device when the component was observed. |
**error** | [**FirmwareError**](FirmwareError.md) |  | [optional]

## Example

```python
from flightctl.models.firmware_component_status import FirmwareComponentStatus

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareComponentStatus from a JSON string
firmware_component_status_instance = FirmwareComponentStatus.from_json(json)
# print the JSON string representation of the object
print(FirmwareComponentStatus.to_json())

# convert the object into a dict
firmware_component_status_dict = firmware_component_status_instance.to_dict()
# create an instance of FirmwareComponentStatus from a dict
firmware_component_status_from_dict = FirmwareComponentStatus.from_dict(firmware_component_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
