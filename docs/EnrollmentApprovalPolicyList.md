# EnrollmentApprovalPolicyList

Tenant-scoped collection of enrollment approval policies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_version** | [**ApiVersion**](ApiVersion.md) |  |
**kind** | **str** | REST resource kind. |
**metadata** | [**ListMeta**](ListMeta.md) |  |
**items** | [**List[EnrollmentApprovalPolicy]**](EnrollmentApprovalPolicy.md) | Enrollment approval policies in this tenant. |

## Example

```python
from flightctl.models.enrollment_approval_policy_list import EnrollmentApprovalPolicyList

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentApprovalPolicyList from a JSON string
enrollment_approval_policy_list_instance = EnrollmentApprovalPolicyList.from_json(json)
# print the JSON string representation of the object
print(EnrollmentApprovalPolicyList.to_json())

# convert the object into a dict
enrollment_approval_policy_list_dict = enrollment_approval_policy_list_instance.to_dict()
# create an instance of EnrollmentApprovalPolicyList from a dict
enrollment_approval_policy_list_from_dict = EnrollmentApprovalPolicyList.from_dict(enrollment_approval_policy_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
