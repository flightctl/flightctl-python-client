# DeviceEnrollmentCredentialOverride

Immutable server-owned record of a revoked enrollment credential flag dismissal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**overridden_at** | **datetime** | The time at which the flag was dismissed. |
**overridden_by** | **str** | The authenticated administrator who dismissed the flag. |
**reason** | **str** | The administrator&#39;s reason for dismissing the flag. |

## Example

```python
from flightctl.models.device_enrollment_credential_override import DeviceEnrollmentCredentialOverride

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceEnrollmentCredentialOverride from a JSON string
device_enrollment_credential_override_instance = DeviceEnrollmentCredentialOverride.from_json(json)
# print the JSON string representation of the object
print(DeviceEnrollmentCredentialOverride.to_json())

# convert the object into a dict
device_enrollment_credential_override_dict = device_enrollment_credential_override_instance.to_dict()
# create an instance of DeviceEnrollmentCredentialOverride from a dict
device_enrollment_credential_override_from_dict = DeviceEnrollmentCredentialOverride.from_dict(device_enrollment_credential_override_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
