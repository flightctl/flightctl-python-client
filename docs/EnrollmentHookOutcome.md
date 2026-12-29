# EnrollmentHookOutcome

Agent-reported result of executing the enrollment hooks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Terminal outcome reported by the agent. |
**message** | **str** | Human-readable detail about the outcome. | [optional]
**observed_at** | **datetime** | Time at which the agent observed the outcome. |

## Example

```python
from flightctl.models.enrollment_hook_outcome import EnrollmentHookOutcome

# TODO update the JSON string below
json = "{}"
# create an instance of EnrollmentHookOutcome from a JSON string
enrollment_hook_outcome_instance = EnrollmentHookOutcome.from_json(json)
# print the JSON string representation of the object
print(EnrollmentHookOutcome.to_json())

# convert the object into a dict
enrollment_hook_outcome_dict = enrollment_hook_outcome_instance.to_dict()
# create an instance of EnrollmentHookOutcome from a dict
enrollment_hook_outcome_from_dict = EnrollmentHookOutcome.from_dict(enrollment_hook_outcome_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
