# DeviceLogRecord

One record of a Device log response. The response body is newline-delimited JSON, carrying one of these objects per line.  A record is either a content record, which carries content and the three flags, or a terminal record, which carries only status and ends the stream. A successful response consists of content records alone and carries no terminal record; a terminal record is always a failure, and its status.code is the HTTP status that would have been used had the failure been detected before the response header was sent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | Log text. A record whose content does not end with a newline is a continuation of the same logical line, so record boundaries never change which lines a reader reconstitutes. May be the empty string: a valid source with no matching content returns exactly one record whose content is empty. | [optional]
**backlog_complete** | **bool** | Marks the transition from the backlog to live output when following. | [optional] [default to False]
**truncated** | **bool** | Reports that the service line cap was reached, making this the final content record. Truncation is a success, and is never set on a terminal record. | [optional] [default to False]
**rotated** | **bool** | Reports the first content read from a replacement file after rotation. It is informational and the retrieval continues. | [optional] [default to False]
**status** | [**Status**](Status.md) |  | [optional]

## Example

```python
from flightctl.models.device_log_record import DeviceLogRecord

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceLogRecord from a JSON string
device_log_record_instance = DeviceLogRecord.from_json(json)
# print the JSON string representation of the object
print(DeviceLogRecord.to_json())

# convert the object into a dict
device_log_record_dict = device_log_record_instance.to_dict()
# create an instance of DeviceLogRecord from a dict
device_log_record_from_dict = DeviceLogRecord.from_dict(device_log_record_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
