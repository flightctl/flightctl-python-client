# FirmwareAttemptUpdater

FirmwareAttemptUpdater identifies the updater release pinned for an attempt. It is absent when the attempt was rejected before an updater release was selected.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the updater. |
**version** | **str** | Version of the updater release. |
**build_digest** | **str** | Digest of the immutable delivery image of the updater release. |
**protocol** | **int** | Version of the firmware workflow protocol that the updater release implements. |
**schema_digest** | **str** | Digest of the configuration schema that the attempt was validated against. |
**config_digest** | **str** | Digest of the updater configuration that the attempt applies. |
**manifest_digest** | **str** | Digest of the verified extraction manifest of the updater package. It is required before the updater changes the device. | [optional]

## Example

```python
from flightctl.models.firmware_attempt_updater import FirmwareAttemptUpdater

# TODO update the JSON string below
json = "{}"
# create an instance of FirmwareAttemptUpdater from a JSON string
firmware_attempt_updater_instance = FirmwareAttemptUpdater.from_json(json)
# print the JSON string representation of the object
print(FirmwareAttemptUpdater.to_json())

# convert the object into a dict
firmware_attempt_updater_dict = firmware_attempt_updater_instance.to_dict()
# create an instance of FirmwareAttemptUpdater from a dict
firmware_attempt_updater_from_dict = FirmwareAttemptUpdater.from_dict(firmware_attempt_updater_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
