# EnrollmentApprovalPolicyStatus

Server-owned enrollment policy accounting.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enrollment_count** | **int** | Server-owned lifetime count of committed automatic approvals, initialized to zero. | [readonly]

## Example

```python
from flightctl.models.enrollment_approval_policy_status import EnrollmentApprovalPolicyStatus

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentApprovalPolicyStatus from a JSON string
enrollment_approval_policy_status_instance = EnrollmentApprovalPolicyStatus.from_json(json)
# print the JSON string representation of the object
print(EnrollmentApprovalPolicyStatus.to_json())

# convert the object into a dict
enrollment_approval_policy_status_dict = enrollment_approval_policy_status_instance.to_dict()
# create an instance of EnrollmentApprovalPolicyStatus from a dict
enrollment_approval_policy_status_from_dict = EnrollmentApprovalPolicyStatus.from_dict(enrollment_approval_policy_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
