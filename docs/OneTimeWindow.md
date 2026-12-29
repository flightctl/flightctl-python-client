# OneTimeWindow

A date-specific maintenance window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** | Exact calendar date on which the one-time window opens, for example 2026-11-15. |
**start_time** | **str** | Local time at which the one-time window opens on the specified date, relative to the schedule timeZone or the device local time zone when timeZone is omitted, for example 22:00. |
**start_grace_duration** | **str** | The maximum duration allowed for the action to complete. The duration should be specified as a positive integer followed by a time unit. Supported time units are: &#x60;s&#x60; for seconds, &#x60;m&#x60; for minutes, &#x60;h&#x60; for hours. |
**time_zone** | **str** | Time zone identifiers follow the IANA format AREA/LOCATION, where AREA represents a continent or ocean, and LOCATION specifies a particular site within that area, for example America/New_York, Europe/Paris. Only unambiguous 3-character time zones are supported (\&quot;GMT\&quot;, \&quot;UTC\&quot;). | [optional]

## Example

```python
from flightctl.models.one_time_window import OneTimeWindow

# TODO update the JSON string below
json = "{}"
# create an instance of OneTimeWindow from a JSON string
one_time_window_instance = OneTimeWindow.from_json(json)
# print the JSON string representation of the object
print(OneTimeWindow.to_json())

# convert the object into a dict
one_time_window_dict = one_time_window_instance.to_dict()
# create an instance of OneTimeWindow from a dict
one_time_window_from_dict = OneTimeWindow.from_dict(one_time_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
