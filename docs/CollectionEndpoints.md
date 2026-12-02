# CollectionEndpoints


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**collection** | **str** |  | 
**type** | **str** |  | 
**endpoints** | **List[str]** |  | 

## Example

```python
from igvf_catalog_async_client.models.collection_endpoints import CollectionEndpoints

# TODO update the JSON string below
json = "{}"
# create an instance of CollectionEndpoints from a JSON string
collection_endpoints_instance = CollectionEndpoints.from_json(json)
# print the JSON string representation of the object
print(CollectionEndpoints.to_json())

# convert the object into a dict
collection_endpoints_dict = collection_endpoints_instance.to_dict()
# create an instance of CollectionEndpoints from a dict
collection_endpoints_from_dict = CollectionEndpoints.from_dict(collection_endpoints_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


