# DeviceEnrollmentCredentialOverrideRequest

Request to dismiss the revoked enrollment credential flag on a device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | The administrator&#39;s reason for dismissing the flag. |

## Example

```python
from flightctl.models.device_enrollment_credential_override_request import DeviceEnrollmentCredentialOverrideRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceEnrollmentCredentialOverrideRequest from a JSON string
device_enrollment_credential_override_request_instance = DeviceEnrollmentCredentialOverrideRequest.from_json(json)
# print the JSON string representation of the object
print(DeviceEnrollmentCredentialOverrideRequest.to_json())

# convert the object into a dict
device_enrollment_credential_override_request_dict = device_enrollment_credential_override_request_instance.to_dict()
# create an instance of DeviceEnrollmentCredentialOverrideRequest from a dict
device_enrollment_credential_override_request_from_dict = DeviceEnrollmentCredentialOverrideRequest.from_dict(device_enrollment_credential_override_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
