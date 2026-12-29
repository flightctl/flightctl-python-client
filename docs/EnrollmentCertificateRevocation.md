# EnrollmentCertificateRevocation

Immutable server-owned enrollment credential revocation state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revoked_at** | **datetime** | The time at which the enrollment credential was revoked. |
**revoked_by** | **str** | The authenticated actor that revoked the enrollment credential. |
**reason** | **str** | The security reason supplied by the authenticated actor. |
**flagging_completed_at** | **datetime** | The time at which affected-device flagging completed. | [optional]

## Example

```python
from flightctl.models.enrollment_certificate_revocation import EnrollmentCertificateRevocation

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentCertificateRevocation from a JSON string
enrollment_certificate_revocation_instance = EnrollmentCertificateRevocation.from_json(json)
# print the JSON string representation of the object
print(EnrollmentCertificateRevocation.to_json())

# convert the object into a dict
enrollment_certificate_revocation_dict = enrollment_certificate_revocation_instance.to_dict()
# create an instance of EnrollmentCertificateRevocation from a dict
enrollment_certificate_revocation_from_dict = EnrollmentCertificateRevocation.from_dict(enrollment_certificate_revocation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
