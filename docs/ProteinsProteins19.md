# ProteinsProteins19


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**protein_1** | [**ProteinsProteins19Protein1**](ProteinsProteins19Protein1.md) |  | 
**protein_2** | [**ProteinsProteins19Protein1**](ProteinsProteins19Protein1.md) |  | 
**detection_method** | **str** |  | 
**detection_method_code** | **str** |  | 
**interaction_type** | **List[str]** |  | 
**interaction_type_code** | **List[str]** |  | 
**confidence_value_biogrid** | **float** |  | 
**confidence_value_intact** | **float** |  | 
**label** | **str** |  | 
**var_class** | **str** |  | 
**method** | **str** |  | 
**source_url** | **str** |  | 
**source** | **str** |  | 
**organism** | **str** |  | 
**pmids** | **List[str]** |  | 
**name** | **str** |  | 
**files_filesets** | **str** |  | [optional] 
**preferred_assay_titles** | **List[str]** |  | [optional] 

## Example

```python
from igvf_catalog_async_client.models.proteins_proteins19 import ProteinsProteins19

# TODO update the JSON string below
json = "{}"
# create an instance of ProteinsProteins19 from a JSON string
proteins_proteins19_instance = ProteinsProteins19.from_json(json)
# print the JSON string representation of the object
print(ProteinsProteins19.to_json())

# convert the object into a dict
proteins_proteins19_dict = proteins_proteins19_instance.to_dict()
# create an instance of ProteinsProteins19 from a dict
proteins_proteins19_from_dict = ProteinsProteins19.from_dict(proteins_proteins19_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


