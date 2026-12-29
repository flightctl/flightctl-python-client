# EnrollmentRequestRejectionStatus

EnrollmentRequestRejectionStatus is the retained server-owned snapshot of a committed manual rejection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rejected_at** | **datetime** | The time at which the request was rejected. |
**rejected_by** | **str** | The name of the rejecter. |
**reason** | **str** | The actor-supplied rejection reason, or \&quot;Manually rejected\&quot; when none was provided. |

## Example

```python
from flightctl.models.enrollment_request_rejection_status import EnrollmentRequestRejectionStatus

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentRequestRejectionStatus from a JSON string
enrollment_request_rejection_status_instance = EnrollmentRequestRejectionStatus.from_json(json)
# print the JSON string representation of the object
print(EnrollmentRequestRejectionStatus.to_json())

# convert the object into a dict
enrollment_request_rejection_status_dict = enrollment_request_rejection_status_instance.to_dict()
# create an instance of EnrollmentRequestRejectionStatus from a dict
enrollment_request_rejection_status_from_dict = EnrollmentRequestRejectionStatus.from_dict(enrollment_request_rejection_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
