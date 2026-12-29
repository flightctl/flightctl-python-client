# FirmwareObservation

FirmwareObservation carries evidence about a firmware component or overlay observed on the device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**producer_identity** | **str** | Identity of the component that produced the observation, when known. | [optional]
**backend** | [**FirmwareObservationBackend**](FirmwareObservationBackend.md) |  | [optional]

## Example

```python
from flightctl.models.firmware_observation import FirmwareObservation

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareObservation from a JSON string
firmware_observation_instance = FirmwareObservation.from_json(json)
# print the JSON string representation of the object
print(FirmwareObservation.to_json())

# convert the object into a dict
firmware_observation_dict = firmware_observation_instance.to_dict()
# create an instance of FirmwareObservation from a dict
firmware_observation_from_dict = FirmwareObservation.from_dict(firmware_observation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
