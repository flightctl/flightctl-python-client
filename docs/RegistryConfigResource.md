# RegistryConfigResource

Registry connection settings with scoped access for device pull contexts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The literal registry prefix followed by the normalized endpoint. |
**type** | **str** | Configuration resource kind. |
**registry** | **str** | Normalized registry host with an optional explicit port. |
**ca_crt** | **str** | Optional base64-encoded PEM certificate bundle. | [optional]
**scheme** | **str** | Protocol used to connect to the registry. |
**skip_server_verification** | **bool** | Whether to skip server certificate verification. |
**access** | [**List[RegistryConfigAccess]**](RegistryConfigAccess.md) | Scoped registry access settings. |

## Example

```python
from flightctl.models.registry_config_resource import RegistryConfigResource

# TODO update the JSON string below
json = "{}"
# create an instance of RegistryConfigResource from a JSON string
registry_config_resource_instance = RegistryConfigResource.from_json(json)
# print the JSON string representation of the object
print(RegistryConfigResource.to_json())

# convert the object into a dict
registry_config_resource_dict = registry_config_resource_instance.to_dict()
# create an instance of RegistryConfigResource from a dict
registry_config_resource_from_dict = RegistryConfigResource.from_dict(registry_config_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
