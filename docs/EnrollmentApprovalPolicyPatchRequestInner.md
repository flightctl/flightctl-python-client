# EnrollmentApprovalPolicyPatchRequestInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **str** | A JSON Pointer path. |
**value** | **object** | The value to add, replace, or test. A remove operation may omit the value. | [optional]
**op** | [**EnrollmentApprovalPolicyPatchOp**](EnrollmentApprovalPolicyPatchOp.md) |  |

## Example

```python
from flightctl.models.enrollment_approval_policy_patch_request_inner import EnrollmentApprovalPolicyPatchRequestInner

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentApprovalPolicyPatchRequestInner from a JSON string
enrollment_approval_policy_patch_request_inner_instance = EnrollmentApprovalPolicyPatchRequestInner.from_json(json)
# print the JSON string representation of the object
print(EnrollmentApprovalPolicyPatchRequestInner.to_json())

# convert the object into a dict
enrollment_approval_policy_patch_request_inner_dict = enrollment_approval_policy_patch_request_inner_instance.to_dict()
# create an instance of EnrollmentApprovalPolicyPatchRequestInner from a dict
enrollment_approval_policy_patch_request_inner_from_dict = EnrollmentApprovalPolicyPatchRequestInner.from_dict(enrollment_approval_policy_patch_request_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
