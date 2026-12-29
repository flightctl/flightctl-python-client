# DeviceEnrollmentCredentialStatus

Server-owned enrollment credential revocation state for a device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revoked** | **bool** | Whether the credential that admitted the device was revoked. |
**override** | [**DeviceEnrollmentCredentialOverride**](DeviceEnrollmentCredentialOverride.md) |  | [optional]

## Example

```python
from flightctl.models.device_enrollment_credential_status import DeviceEnrollmentCredentialStatus

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceEnrollmentCredentialStatus from a JSON string
device_enrollment_credential_status_instance = DeviceEnrollmentCredentialStatus.from_json(json)
# print the JSON string representation of the object
print(DeviceEnrollmentCredentialStatus.to_json())

# convert the object into a dict
device_enrollment_credential_status_dict = device_enrollment_credential_status_instance.to_dict()
# create an instance of DeviceEnrollmentCredentialStatus from a dict
device_enrollment_credential_status_from_dict = DeviceEnrollmentCredentialStatus.from_dict(device_enrollment_credential_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
