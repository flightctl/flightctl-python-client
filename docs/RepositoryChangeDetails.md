# RepositoryChangeDetails

OCI scope details for a Repository creation, specification update, or deletion. The event reason identifies the operation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**detail_type** | **str** | The type of detail for discriminator purposes. |
**updated_fields** | [**List[ResourceUpdatedDetailsUpdatedFields]**](ResourceUpdatedDetailsUpdatedFields.md) | List of fields that were updated in the resource, included on specification updates. | [optional]
**previous_owner** | **str** | The previous owner (if applicable). | [optional]
**new_owner** | **str** | The new owner (if applicable). | [optional]
**previous_oci_scope** | **str** | The former OCI registry location, including any explicit port and namespace or repository path, without credentials. | [optional]
**new_oci_scope** | **str** | The resulting OCI registry location, including any explicit port and namespace or repository path, without credentials. | [optional]

## Example

```python
from flightctl.models.repository_change_details import RepositoryChangeDetails

# TODO update the JSON string below
json = "{}"
# create an instance of RepositoryChangeDetails from a JSON string
repository_change_details_instance = RepositoryChangeDetails.from_json(json)
# print the JSON string representation of the object
print(RepositoryChangeDetails.to_json())

# convert the object into a dict
repository_change_details_dict = repository_change_details_instance.to_dict()
# create an instance of RepositoryChangeDetails from a dict
repository_change_details_from_dict = RepositoryChangeDetails.from_dict(repository_change_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
