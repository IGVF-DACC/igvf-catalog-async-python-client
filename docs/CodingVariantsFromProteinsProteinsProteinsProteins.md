# CodingVariantsFromProteinsProteinsProteinsProteins


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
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
**protein_1** | **str** |  | 
**protein_2** | **str** |  | 

## Example

```python
from igvf_catalog_async_client.models.coding_variants_from_proteins_proteins_proteins_proteins import CodingVariantsFromProteinsProteinsProteinsProteins

# TODO update the JSON string below
json = "{}"
# create an instance of CodingVariantsFromProteinsProteinsProteinsProteins from a JSON string
coding_variants_from_proteins_proteins_proteins_proteins_instance = CodingVariantsFromProteinsProteinsProteinsProteins.from_json(json)
# print the JSON string representation of the object
print(CodingVariantsFromProteinsProteinsProteinsProteins.to_json())

# convert the object into a dict
coding_variants_from_proteins_proteins_proteins_proteins_dict = coding_variants_from_proteins_proteins_proteins_proteins_instance.to_dict()
# create an instance of CodingVariantsFromProteinsProteinsProteinsProteins from a dict
coding_variants_from_proteins_proteins_proteins_proteins_from_dict = CodingVariantsFromProteinsProteinsProteinsProteins.from_dict(coding_variants_from_proteins_proteins_proteins_proteins_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


