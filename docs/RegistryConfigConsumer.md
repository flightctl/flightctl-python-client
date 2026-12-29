# RegistryConfigConsumer

A device pull context and its optional local execution user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Kind of device pull context. |
**user** | **str** | Local account name; omitted or empty selects the existing execution context. | [optional]

## Example

```python
from flightctl.models.registry_config_consumer import RegistryConfigConsumer

# TODO update the JSON string below
json = "{}"
# create an instance of RegistryConfigConsumer from a JSON string
registry_config_consumer_instance = RegistryConfigConsumer.from_json(json)
# print the JSON string representation of the object
print(RegistryConfigConsumer.to_json())

# convert the object into a dict
registry_config_consumer_dict = registry_config_consumer_instance.to_dict()
# create an instance of RegistryConfigConsumer from a dict
registry_config_consumer_from_dict = RegistryConfigConsumer.from_dict(registry_config_consumer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
