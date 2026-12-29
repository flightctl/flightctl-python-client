# RepositorySpec

RepositorySpec describes a configuration repository.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | The HTTP URL to call. |
**type** | **str** | The repository type discriminator. |
**http_config** | [**HttpConfig**](HttpConfig.md) |  | [optional]
**ssh_config** | [**SshConfig**](SshConfig.md) |  | [optional]
**validation_suffix** | **str** | URL suffix used only for validating access to the repository. Users might use the URL field as a root URL to be used by config sources adding suffixes. This will help with the validation of the http endpoint. | [optional]
**registry** | **str** | The OCI registry hostname, FQDN, or IP address with optional port (e.g., quay.io, registry.redhat.io, myregistry.com:5000, 192.168.1.1:5000, [::1]:5000). |
**scheme** | **str** | URL scheme for connecting to the registry. | [optional] [default to 'https']
**access_mode** | **str** | Access mode for the registry: \&quot;Read\&quot; for read-only (pull), \&quot;ReadWrite\&quot; for read-write (pull and push). | [optional] [default to 'Read']
**device_pull_access** | **bool** | Deliver this Repository&#39;s existing credentials, CA and transport settings to devices. This does not change the permissions of the configured credentials. False or omitted disables delivery for both Read and ReadWrite access modes. Service-side Repository access is unchanged. | [optional] [default to False]
**oci_auth** | [**DockerAuth**](DockerAuth.md) |  | [optional]
**ca_crt** | **str** | Base64 encoded root CA. | [optional]
**skip_server_verification** | **bool** | Skip remote server verification. | [optional]
**repository** | **str** | Optional OCI repository path under spec.registry (e.g. my-org/diffs). When set, this object is that repo (&#x60;my-registry.com/my-org/diffs&#x60;), not only a registry. Mutually exclusive with namespace. ImageBuild destination imageName must equal this value. | [optional]
**namespace** | **str** | Optional org/subpath under spec.registry (e.g. my-org). Concrete names are spec.registry/namespace/&lt;name&gt;. Mutually exclusive with repository. Used by delta push (&#x60;{registry}/{namespace}/{imageName}&#x60;). Invalid on an ImageBuild or ImageExport destination Repository. | [optional]
**delta_storage_target** | **bool** | When true, generated deltas are pushed to this object (at most one per org). Auth is the existing ociAuth / accessMode. Placement follows repository / namespace / registry-only as above. | [optional]
**base_images** | [**List[BaseImageEntry]**](BaseImageEntry.md) | Curated list of trusted base images available in this registry. When present, the Image Builder source picker surfaces these entries as selectable options. | [optional]

## Example

```python
from flightctl.models.repository_spec import RepositorySpec

# TODO update the JSON string below
json = "{}"
# create an instance of RepositorySpec from a JSON string
repository_spec_instance = RepositorySpec.from_json(json)
# print the JSON string representation of the object
print(RepositorySpec.to_json())

# convert the object into a dict
repository_spec_dict = repository_spec_instance.to_dict()
# create an instance of RepositorySpec from a dict
repository_spec_from_dict = RepositorySpec.from_dict(repository_spec_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
