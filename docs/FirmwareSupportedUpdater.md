# FirmwareSupportedUpdater

FirmwareSupportedUpdater identifies an updater release that the agent can run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the updater. |
**version** | **str** | Version of the updater release. |
**build_digest** | **str** | Digest of the immutable delivery image of the updater release. |
**descriptor_digest** | **str** | Digest of the exact approved release descriptor reported for acquisition. | [optional]
**protocol** | **int** | Version of the firmware workflow protocol that the updater release implements. |
**schema_digest** | **str** | Digest of the configuration schema of the updater release. |
**cached** | **bool** | Whether the updater release is already available on the device. An updater release that is not cached can still be fetched when it is needed. | [optional]

## Example

```python
from flightctl.models.firmware_supported_updater import FirmwareSupportedUpdater

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareSupportedUpdater from a JSON string
firmware_supported_updater_instance = FirmwareSupportedUpdater.from_json(json)
# print the JSON string representation of the object
print(FirmwareSupportedUpdater.to_json())

# convert the object into a dict
firmware_supported_updater_dict = firmware_supported_updater_instance.to_dict()
# create an instance of FirmwareSupportedUpdater from a dict
firmware_supported_updater_from_dict = FirmwareSupportedUpdater.from_dict(firmware_supported_updater_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
