# HttpConfigResource

HTTPS Repository settings for an authorized device consumer. The service generates this resource when rendering.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Configuration resource kind. |
**name** | **str** | The literal http prefix followed by the Repository name. |
**repository** | **str** | Name of the Repository in the device&#39;s organization. |
**url** | **str** | HTTPS base URL of the Repository. |
**http_config** | [**HttpConfig**](HttpConfig.md) |  | [optional]
**consumer** | [**HttpConfigResourceConsumer**](HttpConfigResourceConsumer.md) |  |

## Example

```python
from flightctl.models.http_config_resource import HttpConfigResource

# TODO update the JSON string below
json = "{}"
# create an instance of HttpConfigResource from a JSON string
http_config_resource_instance = HttpConfigResource.from_json(json)
# print the JSON string representation of the object
print(HttpConfigResource.to_json())

# convert the object into a dict
http_config_resource_dict = http_config_resource_instance.to_dict()
# create an instance of HttpConfigResource from a dict
http_config_resource_from_dict = HttpConfigResource.from_dict(http_config_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
