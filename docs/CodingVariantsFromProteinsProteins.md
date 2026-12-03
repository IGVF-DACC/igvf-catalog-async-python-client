# CodingVariantsFromProteinsProteins


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**coding_variant** | [**CodingVariantsFromProteinsProteinsCodingVariant**](CodingVariantsFromProteinsProteinsCodingVariant.md) |  | 
**proteins_proteins** | [**CodingVariantsFromProteinsProteinsProteinsProteins**](CodingVariantsFromProteinsProteinsProteinsProteins.md) |  | 
**consensus_score** | **float** |  | 
**wt_consensus_score** | **float** |  | 
**log2_fc** | **float** |  | 
**molecular_function** | **str** |  | 
**method** | **str** |  | 
**label** | **str** |  | 
**var_class** | **str** |  | 
**source** | **str** |  | 
**source_url** | **str** |  | 
**name** | **str** |  | 
**inverse_name** | **str** |  | 
**files_filesets** | **str** |  | 
**preferred_assay_titles** | **List[str]** |  | [optional] 

## Example

```python
from igvf_catalog_async_client.models.coding_variants_from_proteins_proteins import CodingVariantsFromProteinsProteins

# TODO update the JSON string below
json = "{}"
# create an instance of CodingVariantsFromProteinsProteins from a JSON string
coding_variants_from_proteins_proteins_instance = CodingVariantsFromProteinsProteins.from_json(json)
# print the JSON string representation of the object
print(CodingVariantsFromProteinsProteins.to_json())

# convert the object into a dict
coding_variants_from_proteins_proteins_dict = coding_variants_from_proteins_proteins_instance.to_dict()
# create an instance of CodingVariantsFromProteinsProteins from a dict
coding_variants_from_proteins_proteins_from_dict = CodingVariantsFromProteinsProteins.from_dict(coding_variants_from_proteins_proteins_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


