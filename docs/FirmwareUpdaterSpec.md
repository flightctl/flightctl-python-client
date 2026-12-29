# FirmwareUpdaterSpec

FirmwareUpdaterSpec selects the approved updater release that applies the firmware, by exact name and version, together with its updater-specific configuration. Executable paths, runtime flags, privileges and trust anchors are not configurable; the approved updater release defines them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the approved updater. In a fleet template the value may use template parameters. |
**version** | **str** | Exact version of the approved updater release. In a fleet template the value may use template parameters. |
**config** | **Dict[str, object]** | Updater-specific desired state and configuration. The updater defines its target model, version intent, and artifact sources. The closed configuration schema of the selected updater release defines every allowed field. In a fleet template, only string fields that the updater release designates as templatable may use template parameters. |

## Example

```python
from flightctl.models.firmware_updater_spec import FirmwareUpdaterSpec

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareUpdaterSpec from a JSON string
firmware_updater_spec_instance = FirmwareUpdaterSpec.from_json(json)
# print the JSON string representation of the object
print(FirmwareUpdaterSpec.to_json())

# convert the object into a dict
firmware_updater_spec_dict = firmware_updater_spec_instance.to_dict()
# create an instance of FirmwareUpdaterSpec from a dict
firmware_updater_spec_from_dict = FirmwareUpdaterSpec.from_dict(firmware_updater_spec_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
