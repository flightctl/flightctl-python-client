# FirmwareSpec

Desired firmware is expressed in the approved updater release's configuration object. When firmware is absent, installed device firmware is left unmanaged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retry_generation** | **int** | Counter that requests a new firmware attempt with unchanged versions and artifacts. Increase it only after the cause of a failed attempt has been resolved. It is not a command to force flashing. | [optional] [default to 0]
**updater** | [**FirmwareUpdaterSpec**](FirmwareUpdaterSpec.md) |  |

## Example

```python
from flightctl.models.firmware_spec import FirmwareSpec

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareSpec from a JSON string
firmware_spec_instance = FirmwareSpec.from_json(json)
# print the JSON string representation of the object
print(FirmwareSpec.to_json())

# convert the object into a dict
firmware_spec_dict = firmware_spec_instance.to_dict()
# create an instance of FirmwareSpec from a dict
firmware_spec_from_dict = FirmwareSpec.from_dict(firmware_spec_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
