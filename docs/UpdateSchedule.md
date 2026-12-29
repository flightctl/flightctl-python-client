# UpdateSchedule

Defines a schedule for an activity. A schedule may contain a complete recurring definition (at and startGraceDuration), one or more oneTimeWindows, or both. at and startGraceDuration must be provided together. The schedule-level timeZone applies to the recurring schedule and to all one-time windows in this object.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time_zone** | **str** | Time zone identifiers follow the IANA format AREA/LOCATION, where AREA represents a continent or ocean, and LOCATION specifies a particular site within that area, for example America/New_York, Europe/Paris. Only unambiguous 3-character time zones are supported (\&quot;GMT\&quot;, \&quot;UTC\&quot;). | [optional]
**at** | **str** | Cron expression format for the recurring schedule. See CronExpression for the supported syntax. | [optional]
**start_grace_duration** | **str** | The maximum duration allowed for the recurring action to complete. | [optional]
**one_time_windows** | [**List[OneTimeWindow]**](OneTimeWindow.md) | Date-specific windows in which the corresponding operation may start. | [optional]

## Example

```python
from flightctl.models.update_schedule import UpdateSchedule

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateSchedule from a JSON string
update_schedule_instance = UpdateSchedule.from_json(json)
# print the JSON string representation of the object
print(UpdateSchedule.to_json())

# convert the object into a dict
update_schedule_dict = update_schedule_instance.to_dict()
# create an instance of UpdateSchedule from a dict
update_schedule_from_dict = UpdateSchedule.from_dict(update_schedule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
