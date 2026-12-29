# EnrollmentCertificateRevocationRequest

Request to revoke an issued enrollment credential.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | The security reason for revoking the enrollment credential. |

## Example

```python
from flightctl.models.enrollment_certificate_revocation_request import EnrollmentCertificateRevocationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentCertificateRevocationRequest from a JSON string
enrollment_certificate_revocation_request_instance = EnrollmentCertificateRevocationRequest.from_json(json)
# print the JSON string representation of the object
print(EnrollmentCertificateRevocationRequest.to_json())

# convert the object into a dict
enrollment_certificate_revocation_request_dict = enrollment_certificate_revocation_request_instance.to_dict()
# create an instance of EnrollmentCertificateRevocationRequest from a dict
enrollment_certificate_revocation_request_from_dict = EnrollmentCertificateRevocationRequest.from_dict(enrollment_certificate_revocation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
