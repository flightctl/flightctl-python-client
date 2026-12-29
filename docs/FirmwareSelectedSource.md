# FirmwareSelectedSource

FirmwareSelectedSource identifies where a selected artifact comes from and its immutable digest, without credentials or signed URL parameters.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | Kind of the artifact source, for example http. |
**identity** | **str** | Sanitized identity of the artifact source. |
**digest** | **str** | Digest of the selected artifact. |

## Example

```python
from flightctl.models.firmware_selected_source import FirmwareSelectedSource

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareSelectedSource from a JSON string
firmware_selected_source_instance = FirmwareSelectedSource.from_json(json)
# print the JSON string representation of the object
print(FirmwareSelectedSource.to_json())

# convert the object into a dict
firmware_selected_source_dict = firmware_selected_source_instance.to_dict()
# create an instance of FirmwareSelectedSource from a dict
firmware_selected_source_from_dict = FirmwareSelectedSource.from_dict(firmware_selected_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
