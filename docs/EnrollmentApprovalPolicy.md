# EnrollmentApprovalPolicy

Tenant-scoped enrollment approval policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_version** | [**ApiVersion**](ApiVersion.md) |  |
**kind** | **str** | REST resource kind. |
**metadata** | [**ObjectMeta**](ObjectMeta.md) |  |
**spec** | [**EnrollmentApprovalPolicySpec**](EnrollmentApprovalPolicySpec.md) |  |
**status** | [**EnrollmentApprovalPolicyStatus**](EnrollmentApprovalPolicyStatus.md) |  | [optional]

## Example

```python
from flightctl.models.enrollment_approval_policy import EnrollmentApprovalPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentApprovalPolicy from a JSON string
enrollment_approval_policy_instance = EnrollmentApprovalPolicy.from_json(json)
# print the JSON string representation of the object
print(EnrollmentApprovalPolicy.to_json())

# convert the object into a dict
enrollment_approval_policy_dict = enrollment_approval_policy_instance.to_dict()
# create an instance of EnrollmentApprovalPolicy from a dict
enrollment_approval_policy_from_dict = EnrollmentApprovalPolicy.from_dict(enrollment_approval_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
