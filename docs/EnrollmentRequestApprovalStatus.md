# EnrollmentRequestApprovalStatus

EnrollmentRequestApprovalStatus represents information about the status of a device enrollment request approval.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**labels** | **Dict[str, str]** | Labels to set on the device. If replaceLabels is false (default), labels are merged with agent-provided labels from the enrollment request. If replaceLabels is true, labels are used as the complete final set ignoring agent-provided labels. | [optional]
**replace_labels** | **bool** | Controls whether labels are merged or replaced during approval. If false (default), labels are merged with agent-provided labels from the enrollment request. If true, labels are used as the complete final set and agent-provided labels are ignored. | [optional] [default to False]
**approved** | **bool** | Indicates whether the request has been approved. |
**resource_version** | **str** | Expected EnrollmentRequest resource version. Required to explicitly approve a manually rejected request; for pending requests it prevents a decision that races another decision. | [optional]
**reason** | **str** | Actor-supplied reason of up to 1,024 characters, recorded in status.rejection.reason when rejecting an enrollment request. Defaults to \&quot;Manually rejected\&quot; when omitted or blank, and is only allowed when approved is false. The limit applies to the trimmed value. | [optional]
**approved_by** | **str** | The name of the approver. |
**approved_at** | **datetime** | The time at which the request was approved. |

## Example

```python
from flightctl.models.enrollment_request_approval_status import EnrollmentRequestApprovalStatus

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentRequestApprovalStatus from a JSON string
enrollment_request_approval_status_instance = EnrollmentRequestApprovalStatus.from_json(json)
# print the JSON string representation of the object
print(EnrollmentRequestApprovalStatus.to_json())

# convert the object into a dict
enrollment_request_approval_status_dict = enrollment_request_approval_status_instance.to_dict()
# create an instance of EnrollmentRequestApprovalStatus from a dict
enrollment_request_approval_status_from_dict = EnrollmentRequestApprovalStatus.from_dict(enrollment_request_approval_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
