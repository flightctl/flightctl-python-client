# FirmwareSelectedArtifact

FirmwareSelectedArtifact identifies the artifact selected for a firmware component or overlay.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | [**FirmwareSelectedSource**](FirmwareSelectedSource.md) |  |
**version** | **str** | Firmware version of the selected artifact. | [optional]

## Example

```python
from flightctl.models.firmware_selected_artifact import FirmwareSelectedArtifact

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareSelectedArtifact from a JSON string
firmware_selected_artifact_instance = FirmwareSelectedArtifact.from_json(json)
# print the JSON string representation of the object
print(FirmwareSelectedArtifact.to_json())

# convert the object into a dict
firmware_selected_artifact_dict = firmware_selected_artifact_instance.to_dict()
# create an instance of FirmwareSelectedArtifact from a dict
firmware_selected_artifact_from_dict = FirmwareSelectedArtifact.from_dict(firmware_selected_artifact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
