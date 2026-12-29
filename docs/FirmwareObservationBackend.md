# FirmwareObservationBackend

FirmwareObservationBackend carries updater-specific observation data and identifies the schema that defines it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**updater** | **str** | Name of the updater that produced the observation. |
**schema_digest** | **str** | Digest of the observation schema that defines data. |
**data** | **Dict[str, object]** | Updater-specific observation data. The observation schema identified by updater and schemaDigest defines every allowed field. |

## Example

```python
from flightctl.models.firmware_observation_backend import FirmwareObservationBackend

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareObservationBackend from a JSON string
firmware_observation_backend_instance = FirmwareObservationBackend.from_json(json)
# print the JSON string representation of the object
print(FirmwareObservationBackend.to_json())

# convert the object into a dict
firmware_observation_backend_dict = firmware_observation_backend_instance.to_dict()
# create an instance of FirmwareObservationBackend from a dict
firmware_observation_backend_from_dict = FirmwareObservationBackend.from_dict(firmware_observation_backend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
