# RegistryConfigAccess

Scoped authentication and the pull contexts authorized to use it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** | Relative OCI repository path; the empty string denotes registry-wide access. |
**authentication** | [**DockerAuth**](DockerAuth.md) |  | [optional]
**consumers** | [**List[RegistryConfigConsumer]**](RegistryConfigConsumer.md) | Device pull contexts using this scoped access. |

## Example

```python
from flightctl.models.registry_config_access import RegistryConfigAccess

# TODO update the JSON string below
json = "{}"
# create an instance of RegistryConfigAccess from a JSON string
registry_config_access_instance = RegistryConfigAccess.from_json(json)
# print the JSON string representation of the object
print(RegistryConfigAccess.to_json())

# convert the object into a dict
registry_config_access_dict = registry_config_access_instance.to_dict()
# create an instance of RegistryConfigAccess from a dict
registry_config_access_from_dict = RegistryConfigAccess.from_dict(registry_config_access_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
