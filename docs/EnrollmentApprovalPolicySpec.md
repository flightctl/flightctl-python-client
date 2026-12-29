# EnrollmentApprovalPolicySpec

Administrative enrollment policy configuration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Whether this policy participates in automatic approval. Defaults to false. | [optional] [default to False]
**certificate_name** | **str** | Immutable name of an enrollment credential CSR in this tenant. An enabled policy requires a currently valid, issued, unrevoked credential. |
**require_tpm_verification** | **bool** | Whether server-verified TPM identity is required. Defaults to false. | [optional] [default to False]
**match_expression** | **str** | Restricted boolean CEL expression. The server validates it when creating an enabled policy, enabling a policy, or changing the expression of an enabled policy. |
**device_labels** | **Dict[str, str]** | Static labels assigned to automatically approved devices; may be empty. |
**allowed_incoming_labels** | **List[str]** | Exact incoming label keys permitted to supplement static device labels. | [optional]
**approval_limit** | **int** | Lifetime automatic approval cap; absent or null is unlimited and zero blocks approvals. | [optional]
**auto_approval_window_days** | **int** | Optional issuance-relative window in whole days. An enabled policy with a window requires authoritative credential issuance time. | [optional]

## Example

```python
from flightctl.models.enrollment_approval_policy_spec import EnrollmentApprovalPolicySpec

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentApprovalPolicySpec from a JSON string
enrollment_approval_policy_spec_instance = EnrollmentApprovalPolicySpec.from_json(json)
# print the JSON string representation of the object
print(EnrollmentApprovalPolicySpec.to_json())

# convert the object into a dict
enrollment_approval_policy_spec_dict = enrollment_approval_policy_spec_instance.to_dict()
# create an instance of EnrollmentApprovalPolicySpec from a dict
enrollment_approval_policy_spec_from_dict = EnrollmentApprovalPolicySpec.from_dict(enrollment_approval_policy_spec_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
