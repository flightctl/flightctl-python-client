# ConfigResource

Typed configuration intent for device components.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The literal http prefix followed by the Repository name. |
**type** | **str** | Configuration resource kind. |
**registry** | **str** | Normalized registry host with an optional explicit port. |
**ca_crt** | **str** | Optional base64-encoded PEM certificate bundle. | [optional]
**scheme** | **str** | Protocol used to connect to the registry. |
**skip_server_verification** | **bool** | Whether to skip server certificate verification. |
**access** | [**List[RegistryConfigAccess]**](RegistryConfigAccess.md) | Scoped registry access settings. |
**repository** | **str** | Name of the Repository in the device&#39;s organization. |
**url** | **str** | HTTPS base URL of the Repository. |
**http_config** | [**HttpConfig**](HttpConfig.md) |  | [optional]
**consumer** | [**HttpConfigResourceConsumer**](HttpConfigResourceConsumer.md) |  |

## Example

```python
from flightctl.models.config_resource import ConfigResource

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigResource from a JSON string
config_resource_instance = ConfigResource.from_json(json)
# print the JSON string representation of the object
print(ConfigResource.to_json())

# convert the object into a dict
config_resource_dict = config_resource_instance.to_dict()
# create an instance of ConfigResource from a dict
config_resource_from_dict = ConfigResource.from_dict(config_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
