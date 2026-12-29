# HttpConfigResourceConsumer

The approved use of this Repository on the device.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Kind of agent consumer authorized to use the Repository. |
**intent_digest** | **str** | Digest of the admitted firmware target. |
**descriptor_digest** | **str** | Digest of the approved updater release descriptor. |

## Example

```python
from flightctl.models.http_config_resource_consumer import HttpConfigResourceConsumer

# TODO update the JSON string below
json = "{}"
# create an instance of HttpConfigResourceConsumer from a JSON string
http_config_resource_consumer_instance = HttpConfigResourceConsumer.from_json(json)
# print the JSON string representation of the object
print(HttpConfigResourceConsumer.to_json())

# convert the object into a dict
http_config_resource_consumer_dict = http_config_resource_consumer_instance.to_dict()
# create an instance of HttpConfigResourceConsumer from a dict
http_config_resource_consumer_from_dict = HttpConfigResourceConsumer.from_dict(http_config_resource_consumer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
