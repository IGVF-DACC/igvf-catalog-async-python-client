# igvf_catalog_async_client.AsyncIgvfCatalogApi

All URIs are relative to *https://catalog-api-dev.demo.igvf.org/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**all_coding_variants_from_genes**](AsyncIgvfCatalogApi.md#all_coding_variants_from_genes) | **GET** /genes/coding-variants/all-scores | 
[**annotations_from_go_terms**](AsyncIgvfCatalogApi.md#annotations_from_go_terms) | **GET** /go-terms/gene-products | 
[**biosamples_from_genomic_elements**](AsyncIgvfCatalogApi.md#biosamples_from_genomic_elements) | **GET** /genomic-elements/biosamples | 
[**biosamples_from_variants**](AsyncIgvfCatalogApi.md#biosamples_from_variants) | **GET** /variants/biosamples | 
[**coding_variants**](AsyncIgvfCatalogApi.md#coding_variants) | **GET** /coding-variants | 
[**coding_variants_count_from_gene**](AsyncIgvfCatalogApi.md#coding_variants_count_from_gene) | **GET** /coding-variants/phenotypes-count | 
[**coding_variants_from_genes**](AsyncIgvfCatalogApi.md#coding_variants_from_genes) | **GET** /genes/coding-variants/scores | 
[**coding_variants_from_phenotypes**](AsyncIgvfCatalogApi.md#coding_variants_from_phenotypes) | **GET** /phenotypes/coding-variants | 
[**coding_variants_from_proteins_proteins**](AsyncIgvfCatalogApi.md#coding_variants_from_proteins_proteins) | **GET** /ppi/coding-variants | 
[**coding_variants_from_variants**](AsyncIgvfCatalogApi.md#coding_variants_from_variants) | **GET** /variants/coding-variants | 
[**coding_variants_summary**](AsyncIgvfCatalogApi.md#coding_variants_summary) | **GET** /coding-variants/phenotypes/score-summary | 
[**collection_endpoints**](AsyncIgvfCatalogApi.md#collection_endpoints) | **GET** /collection-endpoints | 
[**complexes**](AsyncIgvfCatalogApi.md#complexes) | **GET** /complexes | 
[**complexes_from_proteins**](AsyncIgvfCatalogApi.md#complexes_from_proteins) | **GET** /proteins/complexes | 
[**deprecated_coding_variants_summary**](AsyncIgvfCatalogApi.md#deprecated_coding_variants_summary) | **GET** /variants/phenotypes/score-summary | 
[**deprecated_nearest_genes**](AsyncIgvfCatalogApi.md#deprecated_nearest_genes) | **GET** /variants/nearest-genes | 
[**disease_from_variants**](AsyncIgvfCatalogApi.md#disease_from_variants) | **GET** /variants/diseases | 
[**diseases_from_genes**](AsyncIgvfCatalogApi.md#diseases_from_genes) | **GET** /genes/diseases | 
[**drugs**](AsyncIgvfCatalogApi.md#drugs) | **GET** /drugs | 
[**drugs_from_variants**](AsyncIgvfCatalogApi.md#drugs_from_variants) | **GET** /variants/drugs | 
[**enhancer_gene_predictions**](AsyncIgvfCatalogApi.md#enhancer_gene_predictions) | **GET** /enhancer-gene-predictions | 
[**files_filesets**](AsyncIgvfCatalogApi.md#files_filesets) | **GET** /files-filesets | 
[**gene_programs**](AsyncIgvfCatalogApi.md#gene_programs) | **GET** /gene-programs | 
[**gene_programs_from_genes**](AsyncIgvfCatalogApi.md#gene_programs_from_genes) | **GET** /genes/gene-programs | 
[**gene_programs_gene_programs**](AsyncIgvfCatalogApi.md#gene_programs_gene_programs) | **GET** /gene-programs/gene-programs | 
[**genes**](AsyncIgvfCatalogApi.md#genes) | **GET** /genes | 
[**genes_from_diseases**](AsyncIgvfCatalogApi.md#genes_from_diseases) | **GET** /diseases/genes | 
[**genes_from_gene_programs**](AsyncIgvfCatalogApi.md#genes_from_gene_programs) | **GET** /gene-programs/genes | 
[**genes_from_genomic_elements**](AsyncIgvfCatalogApi.md#genes_from_genomic_elements) | **GET** /genomic-elements/genes | 
[**genes_from_pathways**](AsyncIgvfCatalogApi.md#genes_from_pathways) | **GET** /pathways/genes | 
[**genes_from_proteins**](AsyncIgvfCatalogApi.md#genes_from_proteins) | **GET** /proteins/genes | 
[**genes_from_transcripts**](AsyncIgvfCatalogApi.md#genes_from_transcripts) | **GET** /transcripts/genes | 
[**genes_from_variants**](AsyncIgvfCatalogApi.md#genes_from_variants) | **GET** /variants/genes | 
[**genes_genes**](AsyncIgvfCatalogApi.md#genes_genes) | **GET** /genes/genes | 
[**genes_genomic_elements_score_summary**](AsyncIgvfCatalogApi.md#genes_genomic_elements_score_summary) | **GET** /genes/genomic-elements/score-summary | 
[**genes_proteins_from_variants**](AsyncIgvfCatalogApi.md#genes_proteins_from_variants) | **GET** /variants/genes-proteins | 
[**genes_proteins_genes_proteins**](AsyncIgvfCatalogApi.md#genes_proteins_genes_proteins) | **GET** /genes-proteins/genes-proteins | 
[**genes_structure**](AsyncIgvfCatalogApi.md#genes_structure) | **GET** /genes-structure | 
[**genes_transcripts_genes**](AsyncIgvfCatalogApi.md#genes_transcripts_genes) | **GET** /genes/transcripts/genes | 
[**genes_transcripts_genomic_elements**](AsyncIgvfCatalogApi.md#genes_transcripts_genomic_elements) | **GET** /genes/transcripts/genomic-elements | 
[**genes_variants_score_summary**](AsyncIgvfCatalogApi.md#genes_variants_score_summary) | **GET** /genes/variants/score-summary | 
[**genomic_elements**](AsyncIgvfCatalogApi.md#genomic_elements) | **GET** /genomic-elements | 
[**genomic_elements_from_biosamples**](AsyncIgvfCatalogApi.md#genomic_elements_from_biosamples) | **GET** /biosamples/genomic-elements | 
[**genomic_elements_from_genes**](AsyncIgvfCatalogApi.md#genomic_elements_from_genes) | **GET** /genes/genomic-elements | 
[**genomic_elements_from_genomic_elements**](AsyncIgvfCatalogApi.md#genomic_elements_from_genomic_elements) | **GET** /genomic-elements/genomic-elements | 
[**genomic_elements_from_phenotypes**](AsyncIgvfCatalogApi.md#genomic_elements_from_phenotypes) | **GET** /phenotypes/genomic-elements | 
[**genomic_elements_from_variants**](AsyncIgvfCatalogApi.md#genomic_elements_from_variants) | **GET** /variants/genomic-elements | 
[**genomic_elements_from_variants_count**](AsyncIgvfCatalogApi.md#genomic_elements_from_variants_count) | **GET** /variants/predictions-count | 
[**genomic_elements_predictions_from_variant**](AsyncIgvfCatalogApi.md#genomic_elements_predictions_from_variant) | **GET** /variants/genomic-elements/cell-gene-predictions | 
[**go_terms_from_annotations**](AsyncIgvfCatalogApi.md#go_terms_from_annotations) | **GET** /gene-products/go-terms | 
[**grn**](AsyncIgvfCatalogApi.md#grn) | **GET** /gene-regulatory-network | 
[**llm_query**](AsyncIgvfCatalogApi.md#llm_query) | **POST** /llm-query | 
[**motifs**](AsyncIgvfCatalogApi.md#motifs) | **GET** /motifs | 
[**motifs_from_proteins**](AsyncIgvfCatalogApi.md#motifs_from_proteins) | **GET** /proteins/motifs | 
[**nearest_genes**](AsyncIgvfCatalogApi.md#nearest_genes) | **GET** /nearest-genes | 
[**ontology_term**](AsyncIgvfCatalogApi.md#ontology_term) | **GET** /ontology-terms | 
[**ontology_term_children**](AsyncIgvfCatalogApi.md#ontology_term_children) | **GET** /ontology-terms/{ontology_term_id}/children | 
[**ontology_term_parents**](AsyncIgvfCatalogApi.md#ontology_term_parents) | **GET** /ontology-terms/{ontology_term_id}/parents | 
[**ontology_term_transitive_closure**](AsyncIgvfCatalogApi.md#ontology_term_transitive_closure) | **GET** /ontology-terms/{ontology_term_id_start}/transitive-closure/{ontology_term_id_end} | 
[**pathways**](AsyncIgvfCatalogApi.md#pathways) | **GET** /pathways | 
[**pathways_from_genes**](AsyncIgvfCatalogApi.md#pathways_from_genes) | **GET** /genes/pathways | 
[**pathways_from_pathways**](AsyncIgvfCatalogApi.md#pathways_from_pathways) | **GET** /pathways/pathways | 
[**phenotypes_from_coding_variants**](AsyncIgvfCatalogApi.md#phenotypes_from_coding_variants) | **GET** /coding-variants/phenotypes | 
[**phenotypes_from_genomic_elements**](AsyncIgvfCatalogApi.md#phenotypes_from_genomic_elements) | **GET** /genomic-elements/phenotypes | 
[**phenotypes_from_variants**](AsyncIgvfCatalogApi.md#phenotypes_from_variants) | **GET** /variants/phenotypes | 
[**predictions_from_variants**](AsyncIgvfCatalogApi.md#predictions_from_variants) | **GET** /variants/predictions | 
[**proteins**](AsyncIgvfCatalogApi.md#proteins) | **GET** /proteins | 
[**proteins_from_complexes**](AsyncIgvfCatalogApi.md#proteins_from_complexes) | **GET** /complexes/proteins | 
[**proteins_from_genes**](AsyncIgvfCatalogApi.md#proteins_from_genes) | **GET** /genes/proteins | 
[**proteins_from_motifs**](AsyncIgvfCatalogApi.md#proteins_from_motifs) | **GET** /motifs/proteins | 
[**proteins_from_transcripts**](AsyncIgvfCatalogApi.md#proteins_from_transcripts) | **GET** /transcripts/proteins | 
[**proteins_from_variants**](AsyncIgvfCatalogApi.md#proteins_from_variants) | **GET** /variants/proteins | 
[**proteins_proteins**](AsyncIgvfCatalogApi.md#proteins_proteins) | **GET** /proteins/proteins | 
[**proteins_proteins_from_coding_variants**](AsyncIgvfCatalogApi.md#proteins_proteins_from_coding_variants) | **GET** /coding-variants/ppi | 
[**qtl_summary_endpoint**](AsyncIgvfCatalogApi.md#qtl_summary_endpoint) | **GET** /variants/genes/summary | 
[**qtls**](AsyncIgvfCatalogApi.md#qtls) | **GET** /qtls | 
[**studies**](AsyncIgvfCatalogApi.md#studies) | **GET** /studies | 
[**transcripts**](AsyncIgvfCatalogApi.md#transcripts) | **GET** /transcripts | 
[**transcripts_from_genes**](AsyncIgvfCatalogApi.md#transcripts_from_genes) | **GET** /genes/transcripts | 
[**transcripts_from_proteins**](AsyncIgvfCatalogApi.md#transcripts_from_proteins) | **GET** /proteins/transcripts | 
[**variant_by_frequency_source**](AsyncIgvfCatalogApi.md#variant_by_frequency_source) | **GET** /variants/freq | 
[**variant_summary**](AsyncIgvfCatalogApi.md#variant_summary) | **GET** /variants/summary | 
[**variants**](AsyncIgvfCatalogApi.md#variants) | **GET** /variants | 
[**variants_alleles**](AsyncIgvfCatalogApi.md#variants_alleles) | **GET** /variants/gnomad-alleles | 
[**variants_from_biosamples**](AsyncIgvfCatalogApi.md#variants_from_biosamples) | **GET** /biosamples/variants | 
[**variants_from_coding_variants**](AsyncIgvfCatalogApi.md#variants_from_coding_variants) | **GET** /coding-variants/variants | 
[**variants_from_diseases**](AsyncIgvfCatalogApi.md#variants_from_diseases) | **GET** /diseases/variants | 
[**variants_from_drugs**](AsyncIgvfCatalogApi.md#variants_from_drugs) | **GET** /drugs/variants | 
[**variants_from_gene_proteins**](AsyncIgvfCatalogApi.md#variants_from_gene_proteins) | **GET** /genes-proteins/variants | 
[**variants_from_genes**](AsyncIgvfCatalogApi.md#variants_from_genes) | **GET** /genes/variants | 
[**variants_from_genomic_elements**](AsyncIgvfCatalogApi.md#variants_from_genomic_elements) | **GET** /genomic-elements/variants | 
[**variants_from_phenotypes**](AsyncIgvfCatalogApi.md#variants_from_phenotypes) | **GET** /phenotypes/variants | 
[**variants_from_proteins**](AsyncIgvfCatalogApi.md#variants_from_proteins) | **GET** /proteins/variants | 
[**variants_from_variant_id**](AsyncIgvfCatalogApi.md#variants_from_variant_id) | **GET** /variants/variant-ld | 
[**variants_from_variant_id_summary**](AsyncIgvfCatalogApi.md#variants_from_variant_id_summary) | **GET** /variants/variant-ld/summary | 
[**variants_genomic_elements_genes**](AsyncIgvfCatalogApi.md#variants_genomic_elements_genes) | **GET** /variants/genomic-elements/genes | 
[**variants_region_summary**](AsyncIgvfCatalogApi.md#variants_region_summary) | **GET** /variants/region-summary | 


# **all_coding_variants_from_genes**
> List[float] all_coding_variants_from_genes(gene_id, dataset, page=page, limit=limit)

Retrieve a list of all numeric scores of associated coding variants for a gene and a dataset.<br>   Example: gene_id = ENSG00000165841, <br>   dataset = VAMP-seq

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str | 
    dataset = 'dataset_example' # str | 
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.all_coding_variants_from_genes(gene_id, dataset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->all_coding_variants_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->all_coding_variants_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | 
 **dataset** | **str**|  | 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

**List[float]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **annotations_from_go_terms**
> List[AnnotationsFromGoTerms] annotations_from_go_terms(go_term_id, name=name, page=page, limit=limit)

Retrieve annotations associated with a GO term. <br>   Example: go_term_id = GO_1990590, <br>   name = has component<br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.annotations_from_go_terms import AnnotationsFromGoTerms
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    go_term_id = 'go_term_id_example' # str | 
    name = 'name_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.annotations_from_go_terms(go_term_id, name=name, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->annotations_from_go_terms:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->annotations_from_go_terms: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **go_term_id** | **str**|  | 
 **name** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[AnnotationsFromGoTerms]**](AnnotationsFromGoTerms.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **biosamples_from_genomic_elements**
> List[BiosamplesFromGenomicElements] biosamples_from_genomic_elements(region=region, source=source, method=method, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve MPRA experiments by querying positions of genomic elements. Set organism = Mus musculus for mouse MPRA sequences (GRCm39); the default is Homo sapiens (GRCh38). <br>     Set verbose = true to retrieve full info on the cell ontology terms. <br>     The limit parameter controls the page size and can not exceed 50. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="mpra">MPRA</button> </div> <div class="method-example-panel is-active" data-method-example-panel="mpra"> <strong>MPRA:</strong> <div class="method-query-example"> <strong>human IGVF MPRA by region (cardiac muscle cells)</strong>  <ul> <li>organism = Homo sapiens</li> <li>region = chr1:1000216-1000485</li> <li>files_fileset = IGVFFI0625ESRH</li> <li>method = MPRA</li> <li>source = IGVF</li> <li>verbose = true</li> </ul> </div> <div class="method-query-example"> <strong>mouse IGVF MPRA by region (PYS-2 cells)</strong>  <ul> <li>organism = Mus musculus</li> <li>region = chr11:55319627-55319927</li> <li>files_fileset = IGVFFI0975AQKF</li> <li>method = MPRA</li> <li>source = IGVF</li> <li>verbose = true</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.biosamples_from_genomic_elements import BiosamplesFromGenomicElements
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.biosamples_from_genomic_elements(region=region, source=source, method=method, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->biosamples_from_genomic_elements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->biosamples_from_genomic_elements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[BiosamplesFromGenomicElements]**](BiosamplesFromGenomicElements.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **biosamples_from_variants**
> List[BiosamplesFromVariants] biosamples_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, files_fileset=files_fileset, method=method, element_id=element_id, significant=significant, gene_id=gene_id, gene_name=gene_name, phenotype_id=phenotype_id, phenotype_name=phenotype_name, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve data from STARR-seq, BlueSTARR, MPRA, and ColocBoost for a given variant. Set organism = Mus musculus for mouse MPRA sequences (GRCm39); the default is Homo sapiens (GRCh38).<br>     At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, region, method, or files_fileset. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="mpra">MPRA</button> <button class="method-example-tab" data-method-example-tab="starr-seq">STARR-seq</button> <button class="method-example-tab" data-method-example-tab="bluestarr">BlueSTARR</button> <button class="method-example-tab" data-method-example-tab="colocboost">ColocBoost</button> </div> <div class="method-example-panel is-active" data-method-example-panel="mpra"> <strong>MPRA:</strong> <div class="method-query-example"> <strong>human MPRA by variant identifier</strong>  <ul> <li>organism = Homo sapiens</li> <li>spdi = NC_000001.11:1000161:C:A</li> <li>method = MPRA</li> </ul> </div> <div class="method-query-example"> <strong>human MPRA by region</strong>  <ul> <li>organism = Homo sapiens</li> <li>region = chr1:1000160-1000163 (maximum length: 10kb)</li> <li>method = MPRA</li> </ul> </div> <div class="method-query-example"> <strong>mouse MPRA by variant identifier</strong>  <ul> <li>organism = Mus musculus</li> <li>spdi = NC_000077.7:55319687:T:C</li> <li>files_fileset = IGVFFI5939ZOZQ</li> <li>method = MPRA</li> <li>verbose = true</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="starr-seq"> <strong>STARR-seq:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000001.11:14772:C:T</li> <li>method = STARR-seq</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr1:14771-14775 (maximum length: 10kb)</li> <li>method = STARR-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="bluestarr"> <strong>BlueSTARR:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000001.11:100003415:C:A</li> <li>method = BlueSTARR</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr1:100003414-100003418 (maximum length: 10kb)</li> <li>method = BlueSTARR</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="colocboost"> <strong>ColocBoost:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000001.11:155904168:A:G</li> <li>method = ColocBoost</li> </ul> </div> <div class="method-query-example"> <strong>query by variant identifier and gene (gene_name also accepted, e.g. gene_name = RIT1)</strong>  <ul> <li>spdi = NC_000001.11:155904168:A:G</li> <li>method = ColocBoost</li> <li>gene_id = ENSG00000143622</li> </ul> </div> <div class="method-query-example"> <strong>query by variant identifier and phenotype (phenotype_name also accepted, e.g. phenotype_name = type 2 diabetes nephropathy)</strong>  <ul> <li>spdi = NC_000001.11:155904168:A:G</li> <li>method = ColocBoost</li> <li>phenotype_id = EFO_0004997</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.biosamples_from_variants import BiosamplesFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    element_id = 'element_id_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    phenotype_id = 'phenotype_id_example' # str |  (optional)
    phenotype_name = 'phenotype_name_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.biosamples_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, files_fileset=files_fileset, method=method, element_id=element_id, significant=significant, gene_id=gene_id, gene_name=gene_name, phenotype_id=phenotype_id, phenotype_name=phenotype_name, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->biosamples_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->biosamples_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **element_id** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **phenotype_id** | **str**|  | [optional] 
 **phenotype_name** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[BiosamplesFromVariants]**](BiosamplesFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **coding_variants**
> List[CodingVariant31] coding_variants(id=id, name=name, hgvsp=hgvsp, protein_id=protein_id, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, alt_amino_acid=alt_amino_acid, transcript_id=transcript_id, page=page, limit=limit)

Retrieve coding variants annotations. <br>   At least one of these fields is required: id, name, hgvsp, protein_id, uniprot_name, gene_name, transcript_id. <br>   alt_amino_acid filters by the alternate amino acid at the given position (single-letter code, use * for stop codon). <br>   Example: name = SAMD7_ENST00000335556_p.Gly253Asp_c.758_759delinsAC <br>   id = SAMD7_ENST00000335556_p.Gly253Asp_c.758_759delinsAC, <br>   hgvsp = p.Gly253Asp, <br>   gene_name = SAMD7, <br>   protein_id = ENSP00000334668, <br>   uniprot_name = SAMD7_HUMAN, <br>   amino_acid_position = 253 (range values are also available, e.g: range:0-2), <br>   alt_amino_acid = D, <br>   transcript_id = ENST00000335556.<br>   The limit parameter controls the page size and can not exceed 25. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variant31 import CodingVariant31
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    id = 'id_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    hgvsp = 'hgvsp_example' # str |  (optional)
    protein_id = 'protein_id_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    amino_acid_position = 'amino_acid_position_example' # str |  (optional)
    alt_amino_acid = 'alt_amino_acid_example' # str |  (optional)
    transcript_id = 'transcript_id_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.coding_variants(id=id, name=name, hgvsp=hgvsp, protein_id=protein_id, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, alt_amino_acid=alt_amino_acid, transcript_id=transcript_id, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->coding_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->coding_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **hgvsp** | **str**|  | [optional] 
 **protein_id** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **amino_acid_position** | **str**|  | [optional] 
 **alt_amino_acid** | **str**|  | [optional] 
 **transcript_id** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[CodingVariant31]**](CodingVariant31.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **coding_variants_count_from_gene**
> List[MethodCount] coding_variants_count_from_gene(gene_id, files_fileset=files_fileset)

Retrieve counts of coding variants associated with phenotypes.<br>     Example: gene_id = ENSG00000165841, <br>     files_fileset = IGVFFI6893ZOAA.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.method_count import MethodCount
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str | 
    files_fileset = 'files_fileset_example' # str |  (optional)

    try:
        api_response = await api_instance.coding_variants_count_from_gene(gene_id, files_fileset=files_fileset)
        print("The response of AsyncIgvfCatalogApi->coding_variants_count_from_gene:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->coding_variants_count_from_gene: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | 
 **files_fileset** | **str**|  | [optional] 

### Return type

[**List[MethodCount]**](MethodCount.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **coding_variants_from_genes**
> List[CodingVariantsFromGenes] coding_variants_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, method=method, files_fileset=files_fileset, page=page, limit=limit)

Retrieve scores and predictions of associated coding variants for one specific gene.<br>     At least one of these fields is required: gene_id, hgnc_id, gene_name, synonym. <br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="dual-ipa">DUAL-IPA</button> <button class="method-example-tab" data-method-example-tab="esm-1v">ESM-1v</button> <button class="method-example-tab" data-method-example-tab="mutpred2">MutPred2</button> <button class="method-example-tab" data-method-example-tab="sge">SGE</button> <button class="method-example-tab" data-method-example-tab="vamp-seq">VAMP-seq</button> <button class="method-example-tab" data-method-example-tab="painting">Variant painting with fluorescence</button> </div> <div class="method-example-panel is-active" data-method-example-panel="dual-ipa"> <strong>DUAL-IPA:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_name = ACSF3</li> <li>method = DUAL-IPA</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="esm-1v"> <strong>ESM-1v:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000121410</li> <li>method = ESM-1v</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="mutpred2"> <strong>MutPred2:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000196584</li> <li>method = MutPred2</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sge"> <strong>SGE:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000139618</li> <li>method = SGE</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="vamp-seq"> <strong>VAMP-seq:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000165841</li> <li>method = VAMP-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="painting"> <strong>Variant painting with fluorescence:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000133703</li> <li>method = Variant painting with fluorescence</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variants_from_genes import CodingVariantsFromGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.coding_variants_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, method=method, files_fileset=files_fileset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->coding_variants_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->coding_variants_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[CodingVariantsFromGenes]**](CodingVariantsFromGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **coding_variants_from_phenotypes**
> List[CodingVariantsFromPhenotypes] coding_variants_from_phenotypes(phenotype_id=phenotype_id, phenotype_name=phenotype_name, method=method, files_fileset=files_fileset, page=page, limit=limit)

Retrieve coding variants associated with the query phenotype.<br>     For MutPred2 results, the molecular mechanisms it predicts the substitution to disrupt are returned in property_scores. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="dual-ipa">DUAL-IPA</button> <button class="method-example-tab" data-method-example-tab="esm-1v">ESM-1v</button> <button class="method-example-tab" data-method-example-tab="mutpred2">MutPred2</button> <button class="method-example-tab" data-method-example-tab="sge">SGE</button> <button class="method-example-tab" data-method-example-tab="vamp-seq">VAMP-seq</button> <button class="method-example-tab" data-method-example-tab="variant-painting">Variant painting via fluorescence</button> </div> <div class="method-example-panel is-active" data-method-example-panel="dual-ipa"> <strong>DUAL-IPA:</strong> <div class="method-query-example"> <strong>query by phenotype identifier</strong>  <ul> <li>phenotype_id = BAO_0040014</li> <li>method = DUAL-IPA</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI6224HZMG</li> <li>method = DUAL-IPA</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="esm-1v"> <strong>ESM-1v:</strong> <div class="method-query-example"> <strong>query by phenotype identifier</strong>  <ul> <li>phenotype_id = GO_0003674</li> <li>method = ESM-1v</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI8105TNNO</li> <li>method = ESM-1v</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="mutpred2"> <strong>MutPred2:</strong> <div class="method-query-example"> <strong>query by phenotype identifier</strong>  <ul> <li>phenotype_id = GO_0003674</li> <li>method = MutPred2</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI6893ZOAA</li> <li>method = MutPred2</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sge"> <strong>SGE:</strong> <div class="method-query-example"> <strong>query by phenotype identifier</strong>  <ul> <li>phenotype_id = NCIT_C16407</li> <li>method = SGE</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI2810SLAX</li> <li>method = SGE</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="vamp-seq"> <strong>VAMP-seq:</strong> <div class="method-query-example"> <strong>query by phenotype identifier</strong>  <ul> <li>phenotype_id = OBA_0000128</li> <li>method = VAMP-seq</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI0629IIQU</li> <li>method = VAMP-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="variant-painting"> <strong>Variant painting via fluorescence:</strong> <div class="method-query-example"> <strong>query by phenotype identifier</strong>  <ul> <li>phenotype_id = GO_0008104</li> <li>method = Variant painting via fluorescence</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI9499PJFU</li> <li>method = Variant painting via fluorescence</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variants_from_phenotypes import CodingVariantsFromPhenotypes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    phenotype_id = 'phenotype_id_example' # str |  (optional)
    phenotype_name = 'phenotype_name_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.coding_variants_from_phenotypes(phenotype_id=phenotype_id, phenotype_name=phenotype_name, method=method, files_fileset=files_fileset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->coding_variants_from_phenotypes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->coding_variants_from_phenotypes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phenotype_id** | **str**|  | [optional] 
 **phenotype_name** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[CodingVariantsFromPhenotypes]**](CodingVariantsFromPhenotypes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **coding_variants_from_proteins_proteins**
> List[CodingVariantsFromProteinsProteins] coding_variants_from_proteins_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, associated_protein_id=associated_protein_id, associated_protein_name=associated_protein_name, associated_uniprot_name=associated_uniprot_name, associated_uniprot_full_name=associated_uniprot_full_name, associated_dbxrefs=associated_dbxrefs, method=method, files_fileset=files_fileset, consensus_score=consensus_score, wt_consensus_score=wt_consensus_score, log2_fc=log2_fc, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve coding variants tested against a protein-protein interaction (PPI), from Vidal-lab arrayed semi-qY2H assays. consensus_score/wt_consensus_score are arrayed semi-qY2H interaction scores for the variant and reference PPI; log2FC is their log2 fold change.<br>     At least one of these fields is required (either protein in the pair): protein_id, protein_name, uniprot_name, uniprot_full_name, dbxrefs, associated_protein_id, associated_protein_name, associated_uniprot_name, associated_uniprot_full_name, associated_dbxrefs. consensus_score, wt_consensus_score, and log2FC accept gt:, gte:, lt:, lte:.<br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="semi-qy2h">Arrayed semi-qY2H</button> </div> <div class="method-example-panel is-active" data-method-example-panel="semi-qy2h"> <strong>Arrayed semi-qY2H:</strong> <div class="method-query-example"> <strong>Single interaction pair</strong>  <ul> <li>protein_name = ACSF3</li> <li>associated_protein_name = KRT40</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>protein_name = ACSF3</li> <li>method = Arrayed semi-qY2H</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variants_from_proteins_proteins import CodingVariantsFromProteinsProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    associated_protein_id = 'associated_protein_id_example' # str |  (optional)
    associated_protein_name = 'associated_protein_name_example' # str |  (optional)
    associated_uniprot_name = 'associated_uniprot_name_example' # str |  (optional)
    associated_uniprot_full_name = 'associated_uniprot_full_name_example' # str |  (optional)
    associated_dbxrefs = 'associated_dbxrefs_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    consensus_score = 'consensus_score_example' # str |  (optional)
    wt_consensus_score = 'wt_consensus_score_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.coding_variants_from_proteins_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, associated_protein_id=associated_protein_id, associated_protein_name=associated_protein_name, associated_uniprot_name=associated_uniprot_name, associated_uniprot_full_name=associated_uniprot_full_name, associated_dbxrefs=associated_dbxrefs, method=method, files_fileset=files_fileset, consensus_score=consensus_score, wt_consensus_score=wt_consensus_score, log2_fc=log2_fc, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->coding_variants_from_proteins_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->coding_variants_from_proteins_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **associated_protein_id** | **str**|  | [optional] 
 **associated_protein_name** | **str**|  | [optional] 
 **associated_uniprot_name** | **str**|  | [optional] 
 **associated_uniprot_full_name** | **str**|  | [optional] 
 **associated_dbxrefs** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **consensus_score** | **str**|  | [optional] 
 **wt_consensus_score** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[CodingVariantsFromProteinsProteins]**](CodingVariantsFromProteinsProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **coding_variants_from_variants**
> List[CodingVariant31] coding_variants_from_variants(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, page=page, limit=limit)

Retrieve coding variants from dbSNFP associated with a variant.<br>     Example: variant_id = NC_000001.11:65564:A:T, <br>     spdi = NC_000001.11:65564:A:T, <br>     hgvs = NC_000001.11:g.65565A>T, <br>     ca_id = CA337806511, <br>     The limit parameter controls the page size and can not exceed 500.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variant31 import CodingVariant31
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.coding_variants_from_variants(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->coding_variants_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->coding_variants_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[CodingVariant31]**](CodingVariant31.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **coding_variants_summary**
> List[CodingVariantsSummary] coding_variants_summary(variant_id=variant_id, coding_variant_id=coding_variant_id, files_fileset=files_fileset)

Retrieve scores of variants or coding_variants associated with phenotypes. Via coding variants edges.<br>     Either variant_id or coding_variant_name are required. <br>     Example: variant_id = NC_000018.10:31546002:CA:GT, <br>     coding_variant_name = DSG2_ENST00000261590_p.Gln873Val_c.2617_2618delinsGT, <br>     files_fileset = IGVFFI6893ZOAA.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variants_summary import CodingVariantsSummary
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    variant_id = 'variant_id_example' # str |  (optional)
    coding_variant_id = 'coding_variant_id_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)

    try:
        api_response = await api_instance.coding_variants_summary(variant_id=variant_id, coding_variant_id=coding_variant_id, files_fileset=files_fileset)
        print("The response of AsyncIgvfCatalogApi->coding_variants_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->coding_variants_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **variant_id** | **str**|  | [optional] 
 **coding_variant_id** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 

### Return type

[**List[CodingVariantsSummary]**](CodingVariantsSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **collection_endpoints**
> List[CollectionEndpoints] collection_endpoints(collection=collection, type=type)

Look up which API endpoint(s) serve a given ArangoDB node/edge collection name (for example the names listed in a files_fileset's <code>collections</code> property, such as <code>genomic_elements_genes</code>). Useful for scripts/notebooks that need to turn a raw collection name into a matching API call instead of connecting to the database directly.<br><br>With no parameters, returns the entire mapping (every known node and edge collection). Filter by <code>collection</code> (exact collection name) and/or <code>type</code> (<code>node</code> or <code>edge</code>). A collection with an empty <code>endpoints</code> array currently has no dedicated API endpoint.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.collection_endpoints import CollectionEndpoints
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    collection = 'collection_example' # str |  (optional)
    type = 'type_example' # str |  (optional)

    try:
        api_response = await api_instance.collection_endpoints(collection=collection, type=type)
        print("The response of AsyncIgvfCatalogApi->collection_endpoints:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->collection_endpoints: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **collection** | **str**|  | [optional] 
 **type** | **str**|  | [optional] 

### Return type

[**List[CollectionEndpoints]**](CollectionEndpoints.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **complexes**
> List[Complex] complexes(complex_id=complex_id, name=name, description=description, page=page)

Retrieve complexes.<br>   Example: complex_id = CPX-11, <br>   name = SMAD2, <br>   description = phosphorylation. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.complex import Complex
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    complex_id = 'complex_id_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    description = 'description_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)

    try:
        api_response = await api_instance.complexes(complex_id=complex_id, name=name, description=description, page=page)
        print("The response of AsyncIgvfCatalogApi->complexes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->complexes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **complex_id** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **description** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]

### Return type

[**List[Complex]**](Complex.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **complexes_from_proteins**
> List[ComplexesFromProteins] complexes_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve complexes by querying from protein participants. Each record includes protein and complex.<br>   Set verbose = true to retrieve full info on the complexes.<br>   Protein IDs support the following formats: ENSP00000411322.1 or ENSP00000411322 (Ensembl IDs) or P67870 (Uniprot ids)<br>   Example: protein_id = ENSP00000411322.1, <br>   protein_name = CSNK2B, <br>   uniprot_name = CSK2B_HUMAN, <br>   uniprot_full_name = Casein kinase II subunit beta, <br>   dbxrefs = P67870. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.complexes_from_proteins import ComplexesFromProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.complexes_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->complexes_from_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->complexes_from_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[ComplexesFromProteins]**](ComplexesFromProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deprecated_coding_variants_summary**
> List[CodingVariantsSummary] deprecated_coding_variants_summary(variant_id=variant_id, coding_variant_id=coding_variant_id, files_fileset=files_fileset)

DEPRECATED. Please use coding-variants/phenotypes/summary.<br>     Retrieve scores of variants associated with phenotypes. Via coding variants edges.<br>     Either variant_id or coding_variant_name are required. <br>     Example: variant_id = NC_000018.10:31546002:CA:GT, <br>     coding_variant_name = DSG2_ENST00000261590_p.Gln873Val_c.2617_2618delinsGT, <br>     files_fileset = IGVFFI6893ZOAA.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variants_summary import CodingVariantsSummary
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    variant_id = 'variant_id_example' # str |  (optional)
    coding_variant_id = 'coding_variant_id_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)

    try:
        api_response = await api_instance.deprecated_coding_variants_summary(variant_id=variant_id, coding_variant_id=coding_variant_id, files_fileset=files_fileset)
        print("The response of AsyncIgvfCatalogApi->deprecated_coding_variants_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->deprecated_coding_variants_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **variant_id** | **str**|  | [optional] 
 **coding_variant_id** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 

### Return type

[**List[CodingVariantsSummary]**](CodingVariantsSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deprecated_nearest_genes**
> List[Gene] deprecated_nearest_genes(region)

DEPRECATED. Please use /nearest-genes. <br>   Retrieve a list of human genes if region is in a coding variant. Otherwise, it returns the single nearest human gene. <br>   Example: region = chr1:1157520-1158189 (maximum length: 10kb).

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.gene import Gene
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str | 

    try:
        api_response = await api_instance.deprecated_nearest_genes(region)
        print("The response of AsyncIgvfCatalogApi->deprecated_nearest_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->deprecated_nearest_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | 

### Return type

[**List[Gene]**](Gene.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disease_from_variants**
> List[DiseaseFromVariants] disease_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, assertion=assertion, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve diseases and genes associated with the query variant from ClinGen. <br>   At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, or region. <br>   Example: variant_id = NC_000012.12:102917129:T:C <br>   spdi = NC_000012.12:102917129:T:C, <br>   hgvs = NC_000012.12:g.102917130T>C, <br>   rsid = rs62514891, <br>   ca_id = CA114360, <br>   chr = chr12, <br>   region = chr12:102866500-102866700 (maximum length: 10kb), <br>   assertion = Pathogenic, <br>   pmid = 2574002. <br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.disease_from_variants import DiseaseFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    assertion = 'assertion_example' # str |  (optional)
    pmid = 'pmid_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.disease_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, assertion=assertion, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->disease_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->disease_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **assertion** | **str**|  | [optional] 
 **pmid** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[DiseaseFromVariants]**](DiseaseFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **diseases_from_genes**
> List[DiseasesFromGenes] diseases_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, source=source, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve disease-gene pairs from Orphanet, GenCC and ClinGen by genes.<br>     Set verbose = true to retrieve full info on the disease terms, and the variants associated with the disease from ClinGen. <br>     At least one of these fields is required: gene_id, hgnc_id, gene_name, synonym. <br>     Example: gene_id = ENSG00000171759, <br>     gene_name = PAH, <br>     synonym = PKU1, <br>     source = ClinGen, <br>     hgnc_id = HGNC:8582. <br>     The limit parameter controls the page size and can not exceed 25. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.diseases_from_genes import DiseasesFromGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.diseases_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, source=source, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->diseases_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->diseases_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[DiseasesFromGenes]**](DiseasesFromGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **drugs**
> List[Drug] drugs(drug_id=drug_id, name=name, page=page, limit=limit)

Retrieve drugs (chemicals). <br>   Example: drug_id = PA448497 (chemical ids from pharmGKB), <br>   name = aspirin.<br>   The limit parameter controls the page size and can not exceed 1000. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.drug import Drug
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    drug_id = 'drug_id_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.drugs(drug_id=drug_id, name=name, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->drugs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->drugs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drug_id** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[Drug]**](Drug.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **drugs_from_variants**
> List[DrugsFromVariants] drugs_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, phenotype_categories=phenotype_categories, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve drugs associated with the query variants from pharmGKB.<br>   Set verbose = true to retrieve full info on the drugs.<br>   At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, or region. <br>   Example: variant_id = NC_000001.11:230714139:T:G, <br>   spdi = NC_000001.11:230714139:T:G, <br>   hgvs = NC_000001.11:g.230714140T>G, <br>   rsid = rs5050 (at least one of the variant fields needs to be specified), <br>   ca_id = CA10610220, <br>   region = chr3:186741137-186742238 (maximum length: 10kb), <br>   the following filters on variants-drugs association can be combined for query: <br>   pmid = 20824505, <br>   phenotype_categories = Toxicity. <br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.drugs_from_variants import DrugsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    phenotype_categories = 'phenotype_categories_example' # str |  (optional)
    pmid = 'pmid_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.drugs_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, phenotype_categories=phenotype_categories, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->drugs_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->drugs_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **phenotype_categories** | **str**|  | [optional] 
 **pmid** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[DrugsFromVariants]**](DrugsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **enhancer_gene_predictions**
> List[EnhancerGenePredictions] enhancer_gene_predictions(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, method=method, files_fileset=files_fileset, page=page, limit=limit)

Retrieve genomic elements and gene pairs by querying genomic elements.<br>     Set verbose = true to retrieve full info on the genes, genomic element and biosamples.<br>     method can be either ENCODE-rE2G or scE2G; if not provided, both methods are searched. <br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based. <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="encode-re2g">ENCODE-rE2G</button> <button class="method-example-tab" data-method-example-tab="sce2g">scE2G</button> </div> <div class="method-example-panel is-active" data-method-example-panel="encode-re2g"> <strong>ENCODE-rE2G:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000055950</li> <li>method = ENCODE-rE2G</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sce2g"> <strong>scE2G:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000055950</li> <li>method = scE2G</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.enhancer_gene_predictions import EnhancerGenePredictions
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.enhancer_gene_predictions(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, method=method, files_fileset=files_fileset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->enhancer_gene_predictions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->enhancer_gene_predictions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[EnhancerGenePredictions]**](EnhancerGenePredictions.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **files_filesets**
> List[FilesFilesets] files_filesets(file_fileset_id=file_fileset_id, fileset_id=fileset_id, lab=lab, preferred_assay_title=preferred_assay_title, method=method, perturbation=perturbation, donor_id=donor_id, sample_term=sample_term, sample_summary=sample_summary, software=software, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, has_genome_browser_link=has_genome_browser_link, source=source, var_class=var_class, page=page, limit=limit)

Retrieve data about a specific dataset.<br>   Example: file_fileset_id = ENCFF004PFU,<br>  fileset_id = ENCSR359DFW,<br>  lab = jesse-engreitz,<br>  preferred_assay_title = DNase-seq,<br>  method = MPRA,<br>  donor_id = ENCDO000AAK,<br>  sample_term = EFO_0002784,<br>  sample_summary = GM12878,<br>  software = Distal regulation ENCODE-rE2G,<br>  cell_annotation = mesodermal cell, <br>  cell_annotation_term = CL_0000352, <br>  class = prediction,<br>  source = ENCODE.<br>  The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.files_filesets import FilesFilesets
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    file_fileset_id = 'file_fileset_id_example' # str |  (optional)
    fileset_id = 'fileset_id_example' # str |  (optional)
    lab = 'lab_example' # str |  (optional)
    preferred_assay_title = 'preferred_assay_title_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    perturbation = 'perturbation_example' # str |  (optional)
    donor_id = 'donor_id_example' # str |  (optional)
    sample_term = 'sample_term_example' # str |  (optional)
    sample_summary = 'sample_summary_example' # str |  (optional)
    software = 'software_example' # str |  (optional)
    cell_annotation = 'cell_annotation_example' # str |  (optional)
    cell_annotation_term = 'cell_annotation_term_example' # str |  (optional)
    has_genome_browser_link = 'has_genome_browser_link_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    var_class = 'var_class_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.files_filesets(file_fileset_id=file_fileset_id, fileset_id=fileset_id, lab=lab, preferred_assay_title=preferred_assay_title, method=method, perturbation=perturbation, donor_id=donor_id, sample_term=sample_term, sample_summary=sample_summary, software=software, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, has_genome_browser_link=has_genome_browser_link, source=source, var_class=var_class, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->files_filesets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->files_filesets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file_fileset_id** | **str**|  | [optional] 
 **fileset_id** | **str**|  | [optional] 
 **lab** | **str**|  | [optional] 
 **preferred_assay_title** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **perturbation** | **str**|  | [optional] 
 **donor_id** | **str**|  | [optional] 
 **sample_term** | **str**|  | [optional] 
 **sample_summary** | **str**|  | [optional] 
 **software** | **str**|  | [optional] 
 **cell_annotation** | **str**|  | [optional] 
 **cell_annotation_term** | **str**|  | [optional] 
 **has_genome_browser_link** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **var_class** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[FilesFilesets]**](FilesFilesets.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **gene_programs**
> List[GeneProgram] gene_programs(files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, id=id, program_id=program_id, name=name)

Retrieve gene program definitions. Program identifiers are local to the defining file; catalog IDs include that file accession. Pagination is 0-based, with at most 100 results per page.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">Perturb-seq examples from the HCASMC-hTERT gene-program dataset. Membership uses the definition file; regulation and correlation use their respective result files.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="gene-programs-perturb-seq">Perturb-seq</button> </div> <div class="method-example-panel is-active" data-method-example-panel="gene-programs-perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Program definition</strong>  <ul> <li>id = IGVFFI9532OEFJ_GP_1</li> </ul> </div> <div class="method-query-example"> <strong>File-local program identifier</strong>  <ul> <li>program_id = GP_1</li> <li>files_fileset = IGVFFI9532OEFJ</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.gene_program import GeneProgram
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    treatment_term_id = 'treatment_term_id_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 25 # int |  (optional) (default to 25)
    id = 'id_example' # str |  (optional)
    program_id = 'program_id_example' # str |  (optional)
    name = 'name_example' # str |  (optional)

    try:
        api_response = await api_instance.gene_programs(files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, id=id, program_id=program_id, name=name)
        print("The response of AsyncIgvfCatalogApi->gene_programs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->gene_programs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **treatment_term_id** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 25]
 **id** | **str**|  | [optional] 
 **program_id** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 

### Return type

[**List[GeneProgram]**](GeneProgram.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **gene_programs_from_genes**
> List[GeneProgramsFromGenes] gene_programs_from_genes(files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, gene_id=gene_id, gene_name=gene_name, hgnc_id=hgnc_id, synonym=synonym, gene_program_id=gene_program_id, label=label, score=score, log2_fc=log2_fc, neg_log10_pvalue_adj=neg_log10_pvalue_adj, significant=significant, verbose=verbose)

Retrieve gene program membership weights and regulator effects for a gene. Filter label to distinguish membership from regulation. Numeric filters accept gt:, gte:, lt:, lte:. Pagination is 0-based; maximum page size is 100.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">Perturb-seq examples from the HCASMC-hTERT gene-program dataset. Membership uses the definition file; regulation and correlation use their respective result files.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="genes-gene-programs-perturb-seq">Perturb-seq</button> </div> <div class="method-example-panel is-active" data-method-example-panel="genes-gene-programs-perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Programs containing ACTB</strong>  <ul> <li>gene_id = ENSG00000075624</li> <li>label = gene program membership</li> <li>files_fileset = IGVFFI9532OEFJ</li> </ul> </div> <div class="method-query-example"> <strong>Programs regulated by AAGAB</strong>  <ul> <li>gene_id = ENSG00000103591</li> <li>label = gene program regulation</li> <li>files_fileset = IGVFFI7611VVSS</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.gene_programs_from_genes import GeneProgramsFromGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    treatment_term_id = 'treatment_term_id_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 25 # int |  (optional) (default to 25)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    gene_program_id = 'gene_program_id_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    score = 'score_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    verbose = false # str |  (optional) (default to false)

    try:
        api_response = await api_instance.gene_programs_from_genes(files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, gene_id=gene_id, gene_name=gene_name, hgnc_id=hgnc_id, synonym=synonym, gene_program_id=gene_program_id, label=label, score=score, log2_fc=log2_fc, neg_log10_pvalue_adj=neg_log10_pvalue_adj, significant=significant, verbose=verbose)
        print("The response of AsyncIgvfCatalogApi->gene_programs_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->gene_programs_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **treatment_term_id** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 25]
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **gene_program_id** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **score** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **verbose** | **str**|  | [optional] [default to false]

### Return type

[**List[GeneProgramsFromGenes]**](GeneProgramsFromGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **gene_programs_gene_programs**
> List[GeneProgramsGenePrograms] gene_programs_gene_programs(gene_program_id, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, associated_gene_program_id=associated_gene_program_id, pearson_correlation=pearson_correlation, verbose=verbose)

Retrieve program-program correlations in perturbation log2FC. Matches either endpoint; optional associated_gene_program_id restricts the pair. Pearson filters accept gt:, gte:, lt:, lte: and exclude missing coefficients. Pagination is 0-based; maximum page size is 100.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">Perturb-seq examples from the HCASMC-hTERT gene-program dataset. Membership uses the definition file; regulation and correlation use their respective result files.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="gene-programs-gene-programs-perturb-seq">Perturb-seq</button> </div> <div class="method-example-panel is-active" data-method-example-panel="gene-programs-gene-programs-perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Correlations for GP_1</strong>  <ul> <li>gene_program_id = IGVFFI9532OEFJ_GP_1</li> <li>files_fileset = IGVFFI9407YNQA</li> </ul> </div> <div class="method-query-example"> <strong>Correlation between GP_1 and GP_2</strong>  <ul> <li>gene_program_id = IGVFFI9532OEFJ_GP_1</li> <li>associated_gene_program_id = IGVFFI9532OEFJ_GP_2</li> <li>files_fileset = IGVFFI9407YNQA</li> <li>pearson_correlation = lt:0</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.gene_programs_gene_programs import GeneProgramsGenePrograms
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_program_id = 'gene_program_id_example' # str | Catalog program key including defining file accession, or document ID.
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    treatment_term_id = 'treatment_term_id_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 25 # int |  (optional) (default to 25)
    associated_gene_program_id = 'associated_gene_program_id_example' # str |  (optional)
    pearson_correlation = 'pearson_correlation_example' # str |  (optional)
    verbose = false # str |  (optional) (default to false)

    try:
        api_response = await api_instance.gene_programs_gene_programs(gene_program_id, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, associated_gene_program_id=associated_gene_program_id, pearson_correlation=pearson_correlation, verbose=verbose)
        print("The response of AsyncIgvfCatalogApi->gene_programs_gene_programs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->gene_programs_gene_programs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_program_id** | **str**| Catalog program key including defining file accession, or document ID. | 
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **treatment_term_id** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 25]
 **associated_gene_program_id** | **str**|  | [optional] 
 **pearson_correlation** | **str**|  | [optional] 
 **verbose** | **str**|  | [optional] [default to false]

### Return type

[**List[GeneProgramsGenePrograms]**](GeneProgramsGenePrograms.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes**
> List[Gene] genes(gene_id=gene_id, hgnc_id=hgnc_id, entrez=entrez, name=name, region=region, synonym=synonym, collection=collection, study_set=study_set, gene_type=gene_type, organism=organism, page=page, limit=limit)

Retrieve genes.<br>   Example: organism = Homo sapiens, <br>   name = SAMD1, <br>   region = chr1:212565300-212620800, <br>   synonym = CKLF, <br>   collection = ACMG73, <br>   study_set = MorPhiC, <br>   gene_id = ENSG00000187642 (Ensembl ids), <br>   gene_type = protein_coding, <br>   hgnc_id = HGNC:28208, <br>   entrez = ENTREZ:84808. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.gene import Gene
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    entrez = 'entrez_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    collection = 'collection_example' # str |  (optional)
    study_set = 'study_set_example' # str |  (optional)
    gene_type = 'gene_type_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes(gene_id=gene_id, hgnc_id=hgnc_id, entrez=entrez, name=name, region=region, synonym=synonym, collection=collection, study_set=study_set, gene_type=gene_type, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **entrez** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **collection** | **str**|  | [optional] 
 **study_set** | **str**|  | [optional] 
 **gene_type** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[Gene]**](Gene.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_from_diseases**
> List[DiseasesFromGenes] genes_from_diseases(disease_id=disease_id, disease_name=disease_name, source=source, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve disease-gene pairs from Orphanet and GenCC by diseases.<br>     Set verbose = true to retrieve full info on the genes and diseases. <br>     Example: disease_name = fibrosis, <br>     disease_id = Orphanet_586, <br>     source = Orphanet. <br>     Either disease_name or disease_id are required. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.diseases_from_genes import DiseasesFromGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    disease_id = 'disease_id_example' # str |  (optional)
    disease_name = 'disease_name_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_from_diseases(disease_id=disease_id, disease_name=disease_name, source=source, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_from_diseases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_from_diseases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **disease_id** | **str**|  | [optional] 
 **disease_name** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[DiseasesFromGenes]**](DiseasesFromGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_from_gene_programs**
> List[GeneProgramsFromGenes] genes_from_gene_programs(files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, gene_id=gene_id, gene_name=gene_name, hgnc_id=hgnc_id, synonym=synonym, gene_program_id=gene_program_id, label=label, score=score, log2_fc=log2_fc, neg_log10_pvalue_adj=neg_log10_pvalue_adj, significant=significant, verbose=verbose)

Retrieve member genes or regulators for a catalog gene_program_id. Filter label to distinguish membership from regulation. Numeric filters accept gt:, gte:, lt:, lte:. Pagination is 0-based; maximum page size is 100.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">Perturb-seq examples from the HCASMC-hTERT gene-program dataset. Membership uses the definition file; regulation and correlation use their respective result files.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="gene-programs-genes-perturb-seq">Perturb-seq</button> </div> <div class="method-example-panel is-active" data-method-example-panel="gene-programs-genes-perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Members of GP_1</strong>  <ul> <li>gene_program_id = IGVFFI9532OEFJ_GP_1</li> <li>label = gene program membership</li> <li>files_fileset = IGVFFI9532OEFJ</li> </ul> </div> <div class="method-query-example"> <strong>Regulators of GP_1</strong>  <ul> <li>gene_program_id = IGVFFI9532OEFJ_GP_1</li> <li>label = gene program regulation</li> <li>files_fileset = IGVFFI7611VVSS</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.gene_programs_from_genes import GeneProgramsFromGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    treatment_term_id = 'treatment_term_id_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 25 # int |  (optional) (default to 25)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    gene_program_id = 'gene_program_id_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    score = 'score_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    verbose = false # str |  (optional) (default to false)

    try:
        api_response = await api_instance.genes_from_gene_programs(files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id, page=page, limit=limit, gene_id=gene_id, gene_name=gene_name, hgnc_id=hgnc_id, synonym=synonym, gene_program_id=gene_program_id, label=label, score=score, log2_fc=log2_fc, neg_log10_pvalue_adj=neg_log10_pvalue_adj, significant=significant, verbose=verbose)
        print("The response of AsyncIgvfCatalogApi->genes_from_gene_programs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_from_gene_programs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **treatment_term_id** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 25]
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **gene_program_id** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **score** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **verbose** | **str**|  | [optional] [default to false]

### Return type

[**List[GeneProgramsFromGenes]**](GeneProgramsFromGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_from_genomic_elements**
> List[GenesFromGenomicElements] genes_from_genomic_elements(region=region, source_annotation=source_annotation, region_type=region_type, method=method, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, source=source, score=score, effect_size=effect_size, log2_fc=log2_fc, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, z_score=z_score, idr=idr, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve genomic elements and gene pairs by querying genomic elements.<br>     Set organism = Mus musculus for mouse data; the default is Homo sapiens.<br>     At least one of these properties must be defined: region, files_fileset, or method. <br>     Set verbose = true to retrieve full info on the genes and genomic element.<br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="crispr-screen">CRISPR screen</button> <button class="method-example-tab" data-method-example-tab="encode-re2g">ENCODE-rE2G</button> <button class="method-example-tab" data-method-example-tab="perturb-seq">Perturb-seq</button> <button class="method-example-tab" data-method-example-tab="sce2g">scE2G</button> </div> <div class="method-example-panel is-active" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>region = chr1:4126791-4126792 (maximum length: 10kb)</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>files_fileset = ENCFF968BZL</li> <li>method = CRISPR screen</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="encode-re2g"> <strong>ENCODE-rE2G:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>region = chr1:920016-920017 (maximum length: 10kb)</li> <li>method = ENCODE-rE2G</li> <li>files_fileset = ENCFF666WIM</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>files_fileset = ENCFF666WIM</li> <li>method = ENCODE-rE2G</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Query by region</strong>  <ul> <li>region = chr1:212699339-212700840 (maximum length: 10kb)</li> <li>method = Perturb-seq</li> </ul> </div> <div class="method-query-example"> <strong>Query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI3069QCRA</li> <li>method = Perturb-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sce2g"> <strong>scE2G:</strong> <div class="method-query-example"> <strong>Query by region</strong>  <ul> <li>region = chr1:169893055-169894554 (maximum length: 10kb)</li> <li>method = scE2G</li> </ul> </div> <div class="method-query-example"> <strong>Query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI4235YTNW</li> <li>method = scE2G</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_genomic_elements import GenesFromGenomicElements
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str |  (optional)
    source_annotation = 'source_annotation_example' # str |  (optional)
    region_type = 'region_type_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    cell_annotation = 'cell_annotation_example' # str |  (optional)
    cell_annotation_term = 'cell_annotation_term_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    score = 'score_example' # str |  (optional)
    effect_size = 'effect_size_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    z_score = 'z_score_example' # str |  (optional)
    idr = 'idr_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_from_genomic_elements(region=region, source_annotation=source_annotation, region_type=region_type, method=method, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, source=source, score=score, effect_size=effect_size, log2_fc=log2_fc, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, z_score=z_score, idr=idr, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_from_genomic_elements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_from_genomic_elements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | [optional] 
 **source_annotation** | **str**|  | [optional] 
 **region_type** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **cell_annotation** | **str**|  | [optional] 
 **cell_annotation_term** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **score** | **str**|  | [optional] 
 **effect_size** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **z_score** | **str**|  | [optional] 
 **idr** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromGenomicElements]**](GenesFromGenomicElements.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_from_pathways**
> List[GenesFromPathways] genes_from_pathways(pathway_id=pathway_id, pathway_name=pathway_name, name_aliases=name_aliases, disease_ontology_terms=disease_ontology_terms, biological_process=biological_process, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve genes from pathways.<br>   Set verbose = true to retrieve full info on the genes. <br>   At least one of these fields is required: pathway_id, pathway_name, or name_aliases <br>   Example: pathway_id = R-HSA-164843, <br>   pathway_name = 2-LTR circle formation, <br>   name_aliases = 2-LTR circle formation, <br>   disease_ontology_terms = DOID_526, <br>   biological_process = GO_0006015. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_pathways import GenesFromPathways
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    pathway_id = 'pathway_id_example' # str |  (optional)
    pathway_name = 'pathway_name_example' # str |  (optional)
    name_aliases = 'name_aliases_example' # str |  (optional)
    disease_ontology_terms = 'disease_ontology_terms_example' # str |  (optional)
    biological_process = 'biological_process_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_from_pathways(pathway_id=pathway_id, pathway_name=pathway_name, name_aliases=name_aliases, disease_ontology_terms=disease_ontology_terms, biological_process=biological_process, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_from_pathways:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_from_pathways: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pathway_id** | **str**|  | [optional] 
 **pathway_name** | **str**|  | [optional] 
 **name_aliases** | **str**|  | [optional] 
 **disease_ontology_terms** | **str**|  | [optional] 
 **biological_process** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromPathways]**](GenesFromPathways.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_from_proteins**
> List[GenesFromProteins] genes_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve genes from proteins.<br>   Set verbose = true to retrieve full info on the genes.<br>   Protein IDs support the following formats: ENSP00000384707.1 or ENSP00000384707 (Ensembl IDs) or P49711-2 (Uniprot ids)<br>   Example: protein_id = ENSP00000384707, <br>   protein_name = CTCF, <br>   uniprot_name = CTCF_HUMAN, <br>   uniprot_full_name = Transcriptional repressor CTCF, <br>   dbxrefs = P49711, <br>   organism = Homo sapiens. <br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_proteins import GenesFromProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_from_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_from_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromProteins]**](GenesFromProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_from_transcripts**
> List[GenesFromTranscripts] genes_from_transcripts(transcript_id=transcript_id, region=region, transcript_type=transcript_type, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve genes from transcripts.<br>     Set verbose = true to retrieve full info on the genes.<br>     At least one of these fields is required: transcript_id, region or transcript_type. <br>     Example: transcript_id = ENST00000440782, <br>     region = chr1:711800-740000, <br>     transcript_type = protein_coding,<br>     organism = Homo sapiens, <br>     transcript_id = ENST00000443707 (Ensembl ID). <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_transcripts import GenesFromTranscripts
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    transcript_id = 'transcript_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    transcript_type = 'transcript_type_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_from_transcripts(transcript_id=transcript_id, region=region, transcript_type=transcript_type, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_from_transcripts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_from_transcripts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcript_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **transcript_type** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromTranscripts]**](GenesFromTranscripts.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_from_variants**
> List[GenesFromVariants] genes_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, neg_log10_pvalue=neg_log10_pvalue, effect_size=effect_size, posterior_inclusion_probability=posterior_inclusion_probability, log2_fc=log2_fc, significant=significant, biosample_term=biosample_term, biological_context=biological_context, label=label, method=method, files_fileset=files_fileset, source=source, name=name, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve variant-gene pairs including eQTLs & splice QTLs from AFGR and eQTL Catalogue, and CRISPR screens from IGVF, by variants.<br>     The following parameters can be used to set thresholds on -log10 p_value: gt (>), gte (>=), lt (<), lte (<=).<br>     posterior_inclusion_probability and log2FC also accept plain numbers (exact match) or the same gt/gte/lt/lte range syntax. significant only accepts true (omit the parameter to not filter on it).<br>     Set verbose = true to retrieve full info on the corresponding variants and genes.<br>     At least one of these properties must be defined: spdi, hgvs, rsid, ca_id, variant_id, region, method, or files_filesets. <br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="eqtl">eQTL</button> <button class="method-example-tab" data-method-example-tab="spliceqtl">spliceQTL</button> <button class="method-example-tab" data-method-example-tab="variant-effects">Variant-EFFECTS</button> <button class="method-example-tab" data-method-example-tab="crispr-screen">CRISPR screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="eqtl"> <strong>eQTL:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>spdi = NC_000001.11:40241653:TGAA:TGAAATTGAA</li> <li>effect_size = gte:0.3</li> <li>method = eQTL</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>region = chr1:40241650-40241759 (maximum length: 10kb)</li> <li>method = eQTL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="spliceqtl"> <strong>spliceQTL:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>spdi = NC_000001.11:898757:AAAAAA:AAAAAAA</li> <li>effect_size = gte:0.3</li> <li>method = spliceQTL</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>region = chr1:898750-898759 (maximum length: 10kb)</li> <li>method = spliceQTL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="variant-effects"> <strong>Variant-EFFECTS:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>spdi = NC_000010.11:79347741:AGGT:TCAG</li> <li>effect_size = lt:-0.6</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>region = chr10:79347740-79347749 (maximum length: 10kb)</li> <li>method = CRISPR screen</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000016.10:28930710:G:A</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr16:28930700-28930800 (maximum length: 10kb)</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>query by significance thresholds</strong>  <ul> <li>region = chr16:28930700-28930800 (maximum length: 10kb)</li> <li>posterior_inclusion_probability = gte:0.1</li> <li>log2FC = lt:-0.5</li> <li>significant = true</li> <li>method = CRISPR screen</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_variants import GenesFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    effect_size = 'effect_size_example' # str |  (optional)
    posterior_inclusion_probability = 'posterior_inclusion_probability_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, neg_log10_pvalue=neg_log10_pvalue, effect_size=effect_size, posterior_inclusion_probability=posterior_inclusion_probability, log2_fc=log2_fc, significant=significant, biosample_term=biosample_term, biological_context=biological_context, label=label, method=method, files_fileset=files_fileset, source=source, name=name, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **effect_size** | **str**|  | [optional] 
 **posterior_inclusion_probability** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromVariants]**](GenesFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_genes**
> List[GenesGenes] genes_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, associated_gene_id=associated_gene_id, associated_hgnc_id=associated_hgnc_id, associated_gene_name=associated_gene_name, associated_synonym=associated_synonym, z_score=z_score, interaction_type=interaction_type, label=label, method=method, pearson_correlation=pearson_correlation, source=source, name=name, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id)

Retrieve coexpressed gene pairs from CoXPresdb, genetic interactions from BioGRID, and IGVF regulator-regulator correlations across gene programs. Filter label and files_fileset to select a relationship and experiment. pearson_correlation accepts gt:, gte:, lt:, lte: and excludes missing coefficients. <br>     The following parameters can be used to set thresholds on z_score: gt (>), gte (>=), lt (<), lte (<=). z_score only exists on CoXPresdb edges; BioGRID edges do not have this field at all.<br>     At least one of these fields is required: gene_id, hgnc_id, gene_name, synonym. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by source</strong> <p class="method-example-description">These examples are grouped by source; use the <code>source</code> filter to return data from a specific source.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="igvf-perturb-seq">Perturb-seq</button> <button class="method-example-tab" data-method-example-tab="biogrid">BioGRID</button> <button class="method-example-tab" data-method-example-tab="coxpresdb">COXPRESdb</button> </div> <div class="method-example-panel is-active" data-method-example-panel="igvf-perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Single regulator pair in IL-1 beta-treated TeloHAEC cells</strong>  <ul> <li>gene_id = ENSG00000000003</li> <li>associated_gene_id = ENSG00000000005</li> <li>label = regulator-regulator correlation</li> <li>files_fileset = IGVFFI6502THLB</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="biogrid"> <strong>BioGRID:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>gene_id = ENSG00000112592</li> <li>associated_gene_id = ENSG00000163132</li> <li>source = BioGRID</li> <li>files_fileset = IGVFFI4317VDGK</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_id = ENSG00000112592</li> <li>source = BioGRID</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="coxpresdb"> <strong>COXPRESdb:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>gene_id = ENSG00000153048</li> <li>associated_gene_id = ENSG00000233369</li> <li>source = COXPRESdb</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_id = ENSG00000153048</li> <li>source = COXPRESdb</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_genes import GenesGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    associated_gene_id = 'associated_gene_id_example' # str |  (optional)
    associated_hgnc_id = 'associated_hgnc_id_example' # str |  (optional)
    associated_gene_name = 'associated_gene_name_example' # str |  (optional)
    associated_synonym = 'associated_synonym_example' # str |  (optional)
    z_score = 'z_score_example' # str |  (optional)
    interaction_type = 'interaction_type_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    pearson_correlation = 'pearson_correlation_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    treatment_term_id = 'treatment_term_id_example' # str |  (optional)

    try:
        api_response = await api_instance.genes_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, associated_gene_id=associated_gene_id, associated_hgnc_id=associated_hgnc_id, associated_gene_name=associated_gene_name, associated_synonym=associated_synonym, z_score=z_score, interaction_type=interaction_type, label=label, method=method, pearson_correlation=pearson_correlation, source=source, name=name, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit, biosample_term=biosample_term, biological_context=biological_context, treatment_term_id=treatment_term_id)
        print("The response of AsyncIgvfCatalogApi->genes_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **associated_gene_id** | **str**|  | [optional] 
 **associated_hgnc_id** | **str**|  | [optional] 
 **associated_gene_name** | **str**|  | [optional] 
 **associated_synonym** | **str**|  | [optional] 
 **z_score** | **str**|  | [optional] 
 **interaction_type** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **pearson_correlation** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **treatment_term_id** | **str**|  | [optional] 

### Return type

[**List[GenesGenes]**](GenesGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_genomic_elements_score_summary**
> GenesGenomicElementsScoreSummary genes_genomic_elements_score_summary(gene_id, score_field, method=method, files_fileset=files_fileset, source=source, biosample_term=biosample_term, biological_context=biological_context, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, page=page, limit=limit)

Observed min/max and counts for a score field across every genomic-element-to-gene edge for one gene - without paginating through the edges themselves.<br>     Optional filters are combined with and matched exactly.<br>     Results are grouped by every distinct combination of those fields plus perturbation, so     measurements from incompatible sources are never pooled. Groups with no numeric scores are omitted, and total_edge_count     only counts edges with a numeric score.<br>     Default page size is 25, maximum 500; pagination is     0-based.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="crispr-screen">CRISPR screen</button> <button class="method-example-tab" data-method-example-tab="perturb-seq">Perturb-seq</button> <button class="method-example-tab" data-method-example-tab="encode-re2g">ENCODE-rE2G</button> <button class="method-example-tab" data-method-example-tab="sce2g">scE2G</button> </div> <div class="method-example-panel is-active" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>Element effect sizes on a CRISPR screen target gene</strong>  <ul> <li>gene_id = ENSG00000102145</li> <li>score_field = effect_size</li> <li>method = CRISPR screen</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Perturb-seq significance distribution for a gene</strong>  <ul> <li>gene_id = ENSG00000108179</li> <li>score_field = neg_log10_pvalue</li> <li>method = Perturb-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="encode-re2g"> <strong>ENCODE-rE2G:</strong> <div class="method-query-example"> <strong>ENCODE-rE2G prediction scores for a gene</strong>  <ul> <li>gene_id = ENSG00000108179</li> <li>score_field = score</li> <li>method = ENCODE-rE2G</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sce2g"> <strong>scE2G:</strong> <div class="method-query-example"> <strong>scE2G prediction scores for a gene</strong>  <ul> <li>gene_id = ENSG00000108179</li> <li>score_field = score</li> <li>method = scE2G</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_genomic_elements_score_summary import GenesGenomicElementsScoreSummary
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str | 
    score_field = 'score_field_example' # str | 
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    cell_annotation = 'cell_annotation_example' # str |  (optional)
    cell_annotation_term = 'cell_annotation_term_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_genomic_elements_score_summary(gene_id, score_field, method=method, files_fileset=files_fileset, source=source, biosample_term=biosample_term, biological_context=biological_context, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_genomic_elements_score_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_genomic_elements_score_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | 
 **score_field** | **str**|  | 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **cell_annotation** | **str**|  | [optional] 
 **cell_annotation_term** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**GenesGenomicElementsScoreSummary**](GenesGenomicElementsScoreSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_proteins_from_variants**
> List[GenesProteinsFromVariants] genes_proteins_from_variants(variant_id, page=page, limit=limit)

Retrieve genes and proteins associated with a variant matched by ID. <br>   Example: variant_id = NC_000001.11:630556:T:C<br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_proteins_from_variants import GenesProteinsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    variant_id = 'variant_id_example' # str | 
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_proteins_from_variants(variant_id, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_proteins_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_proteins_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **variant_id** | **str**|  | 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesProteinsFromVariants]**](GenesProteinsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_proteins_genes_proteins**
> List[GenesProteinsGenesProteins] genes_proteins_genes_proteins(query, page=page, limit=limit)

Retrieve genes or proteins associated with either genes or proteins that match a query. <br>   Example: query = ATF1.<br>   The limit parameter controls the page size of related items and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_proteins_genes_proteins import GenesProteinsGenesProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    query = 'query_example' # str | 
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_proteins_genes_proteins(query, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_proteins_genes_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_proteins_genes_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **str**|  | 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesProteinsGenesProteins]**](GenesProteinsGenesProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_structure**
> List[GenesStructure] genes_structure(gene_id=gene_id, gene_name=gene_name, transcript_id=transcript_id, transcript_name=transcript_name, protein_id=protein_id, protein_name=protein_name, region=region, type=type, organism=organism, page=page, limit=limit)

Retrieve genes structure.<br>   you can filter by one of the four categories: gene, transcript, protein or region. <br>   Example: organism = Homo sapiens, <br>   region = chr1:212565300-212620800, <br>   gene_id = ENSG00000187642 (Ensembl ids), <br>   gene_name = ATF3, <br>   transcript_id = ENST00000443707 (Ensembl ids), <br>   type = exon, <br>   protein_id = ENSP00000305769, <br>   protein_name = SMAD1. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_structure import GenesStructure
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    transcript_id = 'transcript_id_example' # str |  (optional)
    transcript_name = 'transcript_name_example' # str |  (optional)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    type = 'type_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_structure(gene_id=gene_id, gene_name=gene_name, transcript_id=transcript_id, transcript_name=transcript_name, protein_id=protein_id, protein_name=protein_name, region=region, type=type, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_structure:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_structure: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **transcript_id** | **str**|  | [optional] 
 **transcript_name** | **str**|  | [optional] 
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **type** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesStructure]**](GenesStructure.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_transcripts_genes**
> List[GenesTranscriptsGenes] genes_transcripts_genes(gene_id=gene_id, gene_name=gene_name, transcript_id=transcript_id, readout_gene_id=readout_gene_id, readout_gene_name=readout_gene_name, morf_id=morf_id, files_fileset=files_fileset, method=method, perturbation=perturbation, significant=significant, biological_context=biological_context, biosample_term=biosample_term, log2_fc=log2_fc, p_value=p_value, p_value_adj=p_value_adj, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve MORF gene overexpression effects through the source gene–transcript relationship.<br> Source gene_id and transcript_id identify the overexpressed construct; readout_gene_id identifies the readout gene. Filter by a source gene, transcript, readout gene, morf_id, files_fileset, or method. Set verbose=true to expand gene and transcript nodes. Pagination is 0-based; maximum page size is 500.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="morf-screen">MORF screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="morf-screen"> <strong>MORF screen:</strong> <div class="method-query-example"> <strong>AATF transcript overexpression effect on TOX</strong>  <ul> <li>gene_id = ENSG00000275700</li> <li>transcript_id = ENST00000619387</li> <li>readout_gene_id = ENSG00000198846</li> <li>files_fileset = IGVFFI6734IWRB</li> </ul> </div> <div class="method-query-example"> <strong>All MORF effects on TOX</strong>  <ul> <li>readout_gene_id = ENSG00000198846</li> <li>method = MORF screen</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_transcripts_genes import GenesTranscriptsGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    transcript_id = 'transcript_id_example' # str |  (optional)
    readout_gene_id = 'readout_gene_id_example' # str |  (optional)
    readout_gene_name = 'readout_gene_name_example' # str |  (optional)
    morf_id = 'morf_id_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    perturbation = 'perturbation_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    p_value = 'p_value_example' # str |  (optional)
    p_value_adj = 'p_value_adj_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_transcripts_genes(gene_id=gene_id, gene_name=gene_name, transcript_id=transcript_id, readout_gene_id=readout_gene_id, readout_gene_name=readout_gene_name, morf_id=morf_id, files_fileset=files_fileset, method=method, perturbation=perturbation, significant=significant, biological_context=biological_context, biosample_term=biosample_term, log2_fc=log2_fc, p_value=p_value, p_value_adj=p_value_adj, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_transcripts_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_transcripts_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **transcript_id** | **str**|  | [optional] 
 **readout_gene_id** | **str**|  | [optional] 
 **readout_gene_name** | **str**|  | [optional] 
 **morf_id** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **perturbation** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **p_value** | **str**|  | [optional] 
 **p_value_adj** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesTranscriptsGenes]**](GenesTranscriptsGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_transcripts_genomic_elements**
> List[GenesTranscriptsGenomicElements] genes_transcripts_genomic_elements(gene_id=gene_id, gene_name=gene_name, transcript_id=transcript_id, genomic_element_id=genomic_element_id, accessible_region=accessible_region, files_fileset=files_fileset, method=method, perturbation=perturbation, source=source, significant=significant, biological_context=biological_context, biosample_term=biosample_term, base_mean=base_mean, log2_fc=log2_fc, p_value=p_value, p_value_adj=p_value_adj, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve gene overexpression effects on chromatin accessibility through the source gene–transcript relationship.<br> Source gene_id and transcript_id identify the overexpressed construct; genomic_element_id or accessible_region identifies the readout peaks. Filter by a source gene, transcript, peak, region, files_fileset, or method. Set verbose=true to expand gene, transcript, and genomic element nodes. Pagination is 0-based; maximum page size is 500.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="overexpression-atac">ATAC-seq</button> </div> <div class="method-example-panel is-active" data-method-example-panel="overexpression-atac"> <strong>ATAC-seq:</strong> <div class="method-query-example"> <strong>BATF3 transcript overexpression effects on accessibility</strong>  <ul> <li>gene_id = ENSG00000123685</li> <li>transcript_id = ENST00000243440</li> <li>files_fileset = IGVFFI0911IUZS</li> <li>significant = true</li> </ul> </div> <div class="method-query-example"> <strong>Differential accessibility in the second BATF3 analysis</strong>  <ul> <li>files_fileset = IGVFFI2320OTYL</li> <li>p_value_adj = lt:0.05</li> <li>verbose = true</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_transcripts_genomic_elements import GenesTranscriptsGenomicElements
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    transcript_id = 'transcript_id_example' # str |  (optional)
    genomic_element_id = 'genomic_element_id_example' # str |  (optional)
    accessible_region = 'accessible_region_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    perturbation = 'perturbation_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    base_mean = 'base_mean_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    p_value = 'p_value_example' # str |  (optional)
    p_value_adj = 'p_value_adj_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_transcripts_genomic_elements(gene_id=gene_id, gene_name=gene_name, transcript_id=transcript_id, genomic_element_id=genomic_element_id, accessible_region=accessible_region, files_fileset=files_fileset, method=method, perturbation=perturbation, source=source, significant=significant, biological_context=biological_context, biosample_term=biosample_term, base_mean=base_mean, log2_fc=log2_fc, p_value=p_value, p_value_adj=p_value_adj, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_transcripts_genomic_elements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_transcripts_genomic_elements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **transcript_id** | **str**|  | [optional] 
 **genomic_element_id** | **str**|  | [optional] 
 **accessible_region** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **perturbation** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **base_mean** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **p_value** | **str**|  | [optional] 
 **p_value_adj** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesTranscriptsGenomicElements]**](GenesTranscriptsGenomicElements.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genes_variants_score_summary**
> GenesVariantsScoreSummary genes_variants_score_summary(gene_id, score_field, files_fileset=files_fileset, source=source, biosample_term=biosample_term, biological_context=biological_context, perturbation=perturbation, page=page, limit=limit)

Observed min/max and counts for a score field across every IGVF CRISPR screen variant-to-gene edge for one gene - without paginating through the edges themselves. Always restricted to method = "CRISPR screen" and label = "variant effect on gene expression", so QTL records sharing the variants_genes collection (AFGR eQTL/spliceQTL, EBI eQTL Catalog) are excluded.<br>     Optional filters are     combined with and matched exactly. Perturbation filters the stored perturbation field.<br>     Results are grouped by every distinct combination of those fields, so measurements from     incompatible sources are never pooled.     Groups with no numeric scores are omitted, and total_edge_count only counts edges with a     numeric score.<br>     Default page size is 25, maximum 500; pagination is     0-based.<br><br><div class="method-examples"> <strong>Examples by perturbation</strong> <p class="method-example-description">These examples are grouped by CRISPR perturbation type; use the <code>perturbation</code> filter to return data from a specific modality.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="prime-editing">Prime editing</button> <button class="method-example-tab" data-method-example-tab="base-editing">Base editing</button> </div> <div class="method-example-panel is-active" data-method-example-panel="prime-editing"> <strong>Prime editing:</strong> <div class="method-query-example"> <strong>Effect size distribution for a prime-edited gene</strong>  <ul> <li>gene_id = ENSG00000108179</li> <li>score_field = effect_size</li> <li>perturbation = CRISPR prime editing</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="base-editing"> <strong>Base editing:</strong> <div class="method-query-example"> <strong>Effect size distribution for a base-edited gene</strong>  <ul> <li>gene_id = ENSG00000177455</li> <li>score_field = effect_size</li> <li>perturbation = CRISPR base editing</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_variants_score_summary import GenesVariantsScoreSummary
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str | 
    score_field = 'score_field_example' # str | 
    files_fileset = 'files_fileset_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    perturbation = 'perturbation_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genes_variants_score_summary(gene_id, score_field, files_fileset=files_fileset, source=source, biosample_term=biosample_term, biological_context=biological_context, perturbation=perturbation, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genes_variants_score_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genes_variants_score_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | 
 **score_field** | **str**|  | 
 **files_fileset** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **perturbation** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**GenesVariantsScoreSummary**](GenesVariantsScoreSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements**
> List[GenomicElement11] genomic_elements(region=region, source_annotation=source_annotation, type=type, method=method, source=source, organism=organism, page=page, limit=limit, files_fileset=files_fileset)

Retrieve genomic elements.<br>   Example: region = chr1:1157520-1158189, <br>   source_annotation = dELS: distal Enhancer-like signal, <br>   type = candidate cis regulatory element, <br>   files_fileset = IGVFFI5749WPVK, <br>   source = ENCODE. <br>   The limit parameter controls the page size and can not exceed 1000. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genomic_element11 import GenomicElement11
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str |  (optional)
    source_annotation = 'source_annotation_example' # str |  (optional)
    type = 'type_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)

    try:
        api_response = await api_instance.genomic_elements(region=region, source_annotation=source_annotation, type=type, method=method, source=source, organism=organism, page=page, limit=limit, files_fileset=files_fileset)
        print("The response of AsyncIgvfCatalogApi->genomic_elements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | [optional] 
 **source_annotation** | **str**|  | [optional] 
 **type** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 

### Return type

[**List[GenomicElement11]**](GenomicElement11.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements_from_biosamples**
> List[BiosamplesFromGenomicElements] genomic_elements_from_biosamples(biosample_name=biosample_name, method=method, source=source, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve MPRA experiments by querying cell ontology terms. Set organism = Mus musculus for mouse MPRA sequences (GRCm39); the default is Homo sapiens (GRCh38). <br>   Set verbose = true to retrieve full info on the tested genomic elements. <br>   Human MPRA example: organism = Homo sapiens, <br>   biosample_name = hepg2, <br>   method = MPRA, <br>   source = IGVF, <br>   files_fileset = ENCFF475FKV. <br>   Mouse MPRA example: organism = Mus musculus, <br>   files_fileset = IGVFFI0975AQKF (mouse PYS-2 biosample), <br>   method = MPRA, verbose = true. <br>   The limit parameter controls the page size and can not exceed 50. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.biosamples_from_genomic_elements import BiosamplesFromGenomicElements
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    biosample_name = 'biosample_name_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genomic_elements_from_biosamples(biosample_name=biosample_name, method=method, source=source, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genomic_elements_from_biosamples:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements_from_biosamples: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **biosample_name** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[BiosamplesFromGenomicElements]**](BiosamplesFromGenomicElements.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements_from_genes**
> List[GenesFromGenomicElements] genomic_elements_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, method=method, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, source=source, score=score, effect_size=effect_size, log2_fc=log2_fc, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, z_score=z_score, idr=idr, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve genomic elements and gene pairs by querying genes.<br>     Set organism = Mus musculus for mouse data; the default is Homo sapiens.<br>     One of these fields is required: gene_id, hgnc_id, gene_name, synonym, method, or files_fileset. <br>     Set verbose = true to retrieve full info on the genes and genomic element.<br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="crispr-screen">CRISPR screen</button> <button class="method-example-tab" data-method-example-tab="encode-re2g">ENCODE-rE2G</button> <button class="method-example-tab" data-method-example-tab="perturb-seq">Perturb-seq</button> <button class="method-example-tab" data-method-example-tab="sce2g">scE2G</button> </div> <div class="method-example-panel is-active" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>gene_id = ENSG00000116198</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>method = CRISPR screen</li> <li>files_fileset = ENCFF968BZL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="encode-re2g"> <strong>ENCODE-rE2G:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000225880</li> <li>biosample_term = EFO_0002330</li> <li>method = ENCODE-rE2G</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = ENCFF425TLX</li> <li>method = ENCODE-rE2G</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000123685</li> <li>method = Perturb-seq</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI3069QCRA</li> <li>method = Perturb-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sce2g"> <strong>scE2G:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000156875</li> <li>method = scE2G</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI4235YTNW</li> <li>method = scE2G</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_genomic_elements import GenesFromGenomicElements
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    cell_annotation = 'cell_annotation_example' # str |  (optional)
    cell_annotation_term = 'cell_annotation_term_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    score = 'score_example' # str |  (optional)
    effect_size = 'effect_size_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    z_score = 'z_score_example' # str |  (optional)
    idr = 'idr_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genomic_elements_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, method=method, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, cell_annotation=cell_annotation, cell_annotation_term=cell_annotation_term, source=source, score=score, effect_size=effect_size, log2_fc=log2_fc, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, z_score=z_score, idr=idr, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genomic_elements_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **cell_annotation** | **str**|  | [optional] 
 **cell_annotation_term** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **score** | **str**|  | [optional] 
 **effect_size** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **z_score** | **str**|  | [optional] 
 **idr** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromGenomicElements]**](GenesFromGenomicElements.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements_from_genomic_elements**
> List[GenomicElementsFromGenomicElements] genomic_elements_from_genomic_elements(perturbed_region=perturbed_region, accessible_region=accessible_region, promoter_gene_id=promoter_gene_id, promoter_gene_name=promoter_gene_name, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, method=method, source=source, perturbation=perturbation, significant=significant, log2_fc=log2_fc, p_value=p_value, p_value_adj=p_value_adj, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve promoter perturbation effects on chromatin accessibility at target peaks.<br>     Source elements identify perturbed promoters; target elements identify readout peaks.     Filter by perturbed_region (promoter) or accessible_region (readout peak), using chr:start-end, promoter_gene_name or promoter_gene_id, files_fileset, or method.     Set verbose=true to expand both genomic elements and the linked promoter gene record.     Pagination is 0-based; maximum page size is 500.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="perturb-seq">Multiome Perturb-seq</button> </div> <div class="method-example-panel is-active" data-method-example-panel="perturb-seq"> <strong>Multiome Perturb-seq:</strong> <div class="method-query-example"> <strong>Query by perturbed gene</strong>  <ul> <li>promoter_gene_name = YY1</li> <li>method = Multiome Perturb-seq</li> <li>files_fileset = IGVFFI2419ZSGC</li> </ul> </div> <div class="method-query-example"> <strong>Query by readout peak region</strong>  <ul> <li>accessible_region = chr1:3586345-3586846</li> <li>method = Multiome Perturb-seq</li> </ul> </div> <div class="method-query-example"> <strong>Accessibility decreases with adjusted p-value below 0.1</strong>  <ul> <li>method = Multiome Perturb-seq</li> <li>log2FC = lt:0</li> <li>p_value_adj = lt:0.1</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genomic_elements_from_genomic_elements import GenomicElementsFromGenomicElements
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    perturbed_region = 'perturbed_region_example' # str |  (optional)
    accessible_region = 'accessible_region_example' # str |  (optional)
    promoter_gene_id = 'promoter_gene_id_example' # str |  (optional)
    promoter_gene_name = 'promoter_gene_name_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    perturbation = 'perturbation_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    p_value = 'p_value_example' # str |  (optional)
    p_value_adj = 'p_value_adj_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genomic_elements_from_genomic_elements(perturbed_region=perturbed_region, accessible_region=accessible_region, promoter_gene_id=promoter_gene_id, promoter_gene_name=promoter_gene_name, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, method=method, source=source, perturbation=perturbation, significant=significant, log2_fc=log2_fc, p_value=p_value, p_value_adj=p_value_adj, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genomic_elements_from_genomic_elements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements_from_genomic_elements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **perturbed_region** | **str**|  | [optional] 
 **accessible_region** | **str**|  | [optional] 
 **promoter_gene_id** | **str**|  | [optional] 
 **promoter_gene_name** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **perturbation** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **p_value** | **str**|  | [optional] 
 **p_value_adj** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenomicElementsFromGenomicElements]**](GenomicElementsFromGenomicElements.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements_from_phenotypes**
> List[GenomicElementsFromPhenotypes] genomic_elements_from_phenotypes(files_fileset=files_fileset, phenotype_id=phenotype_id, phenotype_name=phenotype_name, method=method, significant=significant, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve genomic elements associated with cell migration or cell population proliferation.<br>     At least one filter is required: phenotype_id, phenotype_name, files_fileset, or method.     Set significant=true to return only significant associations.     Set verbose=true to expand both the genomic element and phenotype records.     Pagination is 0-based; maximum page size is 500.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="crispr-screen">CRISPR screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>Query by phenotype identifier</strong>  <ul> <li>phenotype_id = GO_0008283</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>Cell migration screen</strong>  <ul> <li>phenotype_name = cell migration</li> <li>files_fileset = IGVFFI5135QZCS</li> </ul> </div> <div class="method-query-example"> <strong>K562 proliferation screen</strong>  <ul> <li>phenotype_name = cell population proliferation</li> <li>files_fileset = IGVFFI4336LSYJ</li> </ul> </div> <div class="method-query-example"> <strong>Significant proliferation associations</strong>  <ul> <li>phenotype_id = GO_0008283</li> <li>significant = true</li> <li>verbose = true</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genomic_elements_from_phenotypes import GenomicElementsFromPhenotypes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    files_fileset = 'files_fileset_example' # str |  (optional)
    phenotype_id = 'phenotype_id_example' # str |  (optional)
    phenotype_name = 'phenotype_name_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genomic_elements_from_phenotypes(files_fileset=files_fileset, phenotype_id=phenotype_id, phenotype_name=phenotype_name, method=method, significant=significant, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genomic_elements_from_phenotypes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements_from_phenotypes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **files_fileset** | **str**|  | [optional] 
 **phenotype_id** | **str**|  | [optional] 
 **phenotype_name** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenomicElementsFromPhenotypes]**](GenomicElementsFromPhenotypes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements_from_variants**
> List[GenomicElementsFromVariants] genomic_elements_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, biosample_term=biosample_term, biological_context=biological_context, method=method, files_fileset=files_fileset, page=page, limit=limit)

Retrieve genomic elements associated with a given variant.<br>   Example: variant_id = NC_000001.11:976214:A:G, <br>   hgvs = NC_000001.11:g.976215A>G,<br>   spdi = NC_000001.11:976214:A:G, <br>   rsid = rs7417106, <br>   ca_id = CA507079, <br>   region = chr1:766254-766554, <br>   biosample_term = EFO_0002067, <br>   biological_context = K562, <br>   method = caQTL, <br>   files_fileset = ENCFF103XRK, <br>   The limit parameter controls the page size and can not exceed 300. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genomic_elements_from_variants import GenomicElementsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.genomic_elements_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, biosample_term=biosample_term, biological_context=biological_context, method=method, files_fileset=files_fileset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->genomic_elements_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenomicElementsFromVariants]**](GenomicElementsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements_from_variants_count**
> object genomic_elements_from_variants_count(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, files_fileset=files_fileset)

Retrieve counts of element gene predictions and cell types associated with a given variant.<br>   At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, or files_filesets. <br>   Example: variant_id = NC_000001.11:1628997:GGG:GG,<br>   hgvs = NC_000001.11:g.1629000del,<br>   spdi = NC_000001.11:1628997:GGG:GG,<br>   ca_id = CA1522823495,<br>   files_fileset = ENCFF705MLV.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    files_fileset = 'files_fileset_example' # str |  (optional)

    try:
        api_response = await api_instance.genomic_elements_from_variants_count(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, files_fileset=files_fileset)
        print("The response of AsyncIgvfCatalogApi->genomic_elements_from_variants_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements_from_variants_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **files_fileset** | **str**|  | [optional] 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **genomic_elements_predictions_from_variant**
> GenomicElementsPredictionsFromVariant genomic_elements_predictions_from_variant(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region)

Retrieve predicted associated genes and cell types for a given variant. <br>   Example: variant_id = NC_000012.12:69248967:C:T,<br>   spdi = NC_000012.12:69248967:C:T, <br>   hgvs = NC_000012.12:g.69248968C>T,<br>   rsid = rs544450198,<br>   ca_id = CA10655063,<br>   region = chr1:1157520-1158189 (maximum length: 10kb).

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genomic_elements_predictions_from_variant import GenomicElementsPredictionsFromVariant
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)

    try:
        api_response = await api_instance.genomic_elements_predictions_from_variant(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region)
        print("The response of AsyncIgvfCatalogApi->genomic_elements_predictions_from_variant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->genomic_elements_predictions_from_variant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 

### Return type

[**GenomicElementsPredictionsFromVariant**](GenomicElementsPredictionsFromVariant.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **go_terms_from_annotations**
> List[AnnotationsFromGoTerms] go_terms_from_annotations(query, name=name, page=page, limit=limit)

Retrieve GO terms from either proteins or transcripts. <br>   Example: query = ENSP00000384707, <br>   name = involved in<br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.annotations_from_go_terms import AnnotationsFromGoTerms
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    query = 'query_example' # str | 
    name = 'name_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.go_terms_from_annotations(query, name=name, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->go_terms_from_annotations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->go_terms_from_annotations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **str**|  | 
 **name** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[AnnotationsFromGoTerms]**](AnnotationsFromGoTerms.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **grn**
> List[Grn] grn(regulator_gene_id=regulator_gene_id, regulator_hgnc_id=regulator_hgnc_id, regulator_gene_name=regulator_gene_name, regulator_synonym=regulator_synonym, response_gene_id=response_gene_id, response_hgnc_id=response_hgnc_id, response_gene_name=response_gene_name, response_synonym=response_synonym, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, method=method, files_fileset=files_fileset, significant=significant, perturbation=perturbation, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve regulatory or response genes for a given regulatory gene. The network is modeled as: (regulators) -> (responses).<br>     Set organism = Mus musculus for mouse data; the default is Homo sapiens.<br>     files_fileset filters results to a single files_fileset accession (e.g. files_fileset = IGVFFI3069QCRA). significant only accepts true (omit the parameter to not filter on it).<br>     perturbation accepts CRISPR interference, CRISPR activation, CRISPR knockout, CRISPR cutting, CRISPR base editing, CRISPR prime editing, or ORF overexpression.<br>     MORF screen results return regulator_gene and the specific transcript from genes_transcripts; genomic_element is null. Set verbose = true to expand transcript into an object including its name; otherwise transcript is an ID.<br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="crispr-screen">CRISPR screen</button> <button class="method-example-tab" data-method-example-tab="perturb-seq">Perturb-seq</button> <button class="method-example-tab" data-method-example-tab="morf-screen">MORF screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>regulator_gene_id = ENSG00000143190</li> <li>p_value = gte:0.9</li> <li>method = CRISPR screen</li> <li>perturbation = CRISPR interference</li> <li>files_fileset = IGVFFI1336XWXJ</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>regulator_gene_name = POU2F1</li> <li>method = CRISPR screen</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="perturb-seq"> <strong>Perturb-seq:</strong> <div class="method-query-example"> <strong>Query by regulator gene</strong>  <ul> <li>regulator_gene_id = ENSG00000143190</li> <li>method = Perturb-seq</li> </ul> </div> <div class="method-query-example"> <strong>Query by response gene</strong>  <ul> <li>response_gene_name = TSPAN6</li> <li>method = Perturb-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="morf-screen"> <strong>MORF screen:</strong> <div class="method-query-example"> <strong>AATF overexpression effect on TOX</strong>  <ul> <li>regulator_gene_id = ENSG00000275700</li> <li>response_gene_id = ENSG00000198846</li> <li>method = MORF screen</li> <li>perturbation = ORF overexpression</li> <li>files_fileset = IGVFFI6734IWRB</li> </ul> </div> <div class="method-query-example"> <strong>All MORF effects on TOX</strong>  <ul> <li>response_gene_name = TOX</li> <li>method = MORF screen</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.grn import Grn
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    regulator_gene_id = 'regulator_gene_id_example' # str |  (optional)
    regulator_hgnc_id = 'regulator_hgnc_id_example' # str |  (optional)
    regulator_gene_name = 'regulator_gene_name_example' # str |  (optional)
    regulator_synonym = 'regulator_synonym_example' # str |  (optional)
    response_gene_id = 'response_gene_id_example' # str |  (optional)
    response_hgnc_id = 'response_hgnc_id_example' # str |  (optional)
    response_gene_name = 'response_gene_name_example' # str |  (optional)
    response_synonym = 'response_synonym_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    neg_log10_pvalue_adj = 'neg_log10_pvalue_adj_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    perturbation = 'perturbation_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.grn(regulator_gene_id=regulator_gene_id, regulator_hgnc_id=regulator_hgnc_id, regulator_gene_name=regulator_gene_name, regulator_synonym=regulator_synonym, response_gene_id=response_gene_id, response_hgnc_id=response_hgnc_id, response_gene_name=response_gene_name, response_synonym=response_synonym, neg_log10_pvalue=neg_log10_pvalue, neg_log10_pvalue_adj=neg_log10_pvalue_adj, method=method, files_fileset=files_fileset, significant=significant, perturbation=perturbation, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->grn:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->grn: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **regulator_gene_id** | **str**|  | [optional] 
 **regulator_hgnc_id** | **str**|  | [optional] 
 **regulator_gene_name** | **str**|  | [optional] 
 **regulator_synonym** | **str**|  | [optional] 
 **response_gene_id** | **str**|  | [optional] 
 **response_hgnc_id** | **str**|  | [optional] 
 **response_gene_name** | **str**|  | [optional] 
 **response_synonym** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **neg_log10_pvalue_adj** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **perturbation** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[Grn]**](Grn.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **llm_query**
> LlmQuery llm_query(llm_query_request)

Ask a question that interests you. This API is password protected.<br>   Set verbose = true to retrieve AQL and AQL results.<br>   Example: query = Tell me about the gene SAMD11.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.llm_query import LlmQuery
from igvf_catalog_async_client.models.llm_query_request import LlmQueryRequest
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    llm_query_request = igvf_catalog_async_client.LlmQueryRequest() # LlmQueryRequest | 

    try:
        api_response = await api_instance.llm_query(llm_query_request)
        print("The response of AsyncIgvfCatalogApi->llm_query:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->llm_query: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **llm_query_request** | [**LlmQueryRequest**](LlmQueryRequest.md)|  | 

### Return type

[**LlmQuery**](LlmQuery.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **motifs**
> List[Motif] motifs(tf_name=tf_name, source=source, files_fileset=files_fileset, method=method, organism=organism, page=page, limit=limit)

Retrieve transcription factor binding motifs from HOCOMOCO and SEMpl.<br>     method can be either HOCOMOCO or SEMpl; if not provided, both methods are searched. <br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based. <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="hocomoco">HOCOMOCO</button> <button class="method-example-tab" data-method-example-tab="sempl">SEMpl</button> </div> <div class="method-example-panel is-active" data-method-example-panel="hocomoco"> <strong>HOCOMOCO:</strong> <div class="method-query-example"> <strong>query by tf_name</strong>  <ul> <li>tf_name = STAT3_HUMAN</li> <li>source = HOCOMOCOv11</li> <li>method = HOCOMOCO</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI1626MMBD</li> <li>method = HOCOMOCO</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sempl"> <strong>SEMpl:</strong> <div class="method-query-example"> <strong>query by tf_name</strong>  <ul> <li>tf_name = AHR</li> <li>method = SEMpl</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI5279OTVZ</li> <li>method = SEMpl</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.motif import Motif
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    tf_name = 'tf_name_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.motifs(tf_name=tf_name, source=source, files_fileset=files_fileset, method=method, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->motifs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->motifs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tf_name** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[Motif]**](Motif.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **motifs_from_proteins**
> List[MotifsFromProteins] motifs_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, files_fileset=files_fileset, method=method, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve motifs for proteins.<br>     Set verbose = true to retrieve full info on the motifs.<br>     Protein IDs support the following formats: ENSP00000384707.1 or ENSP00000384707 (Ensembl IDs) or P49711-2 (Uniprot ids)<br>     method can be either HOCOMOCO or SEMpl; if not provided, both methods are searched. <br>     The limit parameter controls the page size and can not exceed 1000. <br>     Pagination is 0-based. <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="hocomoco">HOCOMOCO</button> <button class="method-example-tab" data-method-example-tab="sempl">SEMpl</button> </div> <div class="method-example-panel is-active" data-method-example-panel="hocomoco"> <strong>HOCOMOCO:</strong> <div class="method-query-example"> <strong>query by protein identifier</strong>  <ul> <li>protein_id = ENSP00000384707</li> <li>method = HOCOMOCO</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI1626MMBD</li> <li>method = HOCOMOCO</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sempl"> <strong>SEMpl:</strong> <div class="method-query-example"> <strong>query by protein identifier</strong>  <ul> <li>protein_id = ENSP00000384707</li> <li>method = SEMpl</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI5279OTVZ</li> <li>method = SEMpl</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.motifs_from_proteins import MotifsFromProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.motifs_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, files_fileset=files_fileset, method=method, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->motifs_from_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->motifs_from_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[MotifsFromProteins]**](MotifsFromProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **nearest_genes**
> List[Gene] nearest_genes(region)

Retrieve a list of human genes if region is in a coding variant. Otherwise, it returns the single nearest human gene. <br>   Example: region = chr1:1157520-1158189 (maximum length: 10kb).

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.gene import Gene
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str | 

    try:
        api_response = await api_instance.nearest_genes(region)
        print("The response of AsyncIgvfCatalogApi->nearest_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->nearest_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | 

### Return type

[**List[Gene]**](Gene.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ontology_term**
> List[OntologyTerm] ontology_term(term_id=term_id, name=name, synonyms=synonyms, source=source, subontology=subontology, files_fileset=files_fileset, page=page, limit=limit)

Retrieve ontology terms.<br>   Example: term_id = Orphanet_101435, <br>   name = Rare genetic eye disease, <br>   synonyms = WTC11, <br>   source = EFO, <br>   subontology = molecular_function, <br>   files_fileset = IGVFFI7407XTPX. <br>   The limit parameter controls the page size and can not exceed 1000. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.ontology_term import OntologyTerm
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    term_id = 'term_id_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    synonyms = 'synonyms_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    subontology = 'subontology_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.ontology_term(term_id=term_id, name=name, synonyms=synonyms, source=source, subontology=subontology, files_fileset=files_fileset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->ontology_term:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->ontology_term: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **term_id** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **synonyms** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **subontology** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[OntologyTerm]**](OntologyTerm.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ontology_term_children**
> List[OntologyTermChildren] ontology_term_children(ontology_term_id, page=page, limit=limit)

Retrieve all child nodes of an ontology term.<br>   Example: ontology_term_id = CHEBI_20857. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.ontology_term_children import OntologyTermChildren
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    ontology_term_id = 'ontology_term_id_example' # str | 
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.ontology_term_children(ontology_term_id, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->ontology_term_children:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->ontology_term_children: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ontology_term_id** | **str**|  | 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[OntologyTermChildren]**](OntologyTermChildren.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ontology_term_parents**
> List[OntologyTermChildren] ontology_term_parents(ontology_term_id, page=page, limit=limit)

Retrieve all parent nodes of an ontology term.<br>   Example: ontology_term_id = CHEBI_100001. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.ontology_term_children import OntologyTermChildren
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    ontology_term_id = 'ontology_term_id_example' # str | 
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.ontology_term_parents(ontology_term_id, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->ontology_term_parents:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->ontology_term_parents: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ontology_term_id** | **str**|  | 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[OntologyTermChildren]**](OntologyTermChildren.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ontology_term_transitive_closure**
> OntologyTermTransitiveClosure ontology_term_transitive_closure(ontology_term_id_start, ontology_term_id_end)

Retrieve all paths between two ontology terms (i.e. transitive closure).<br>   Example: ontology_term_id_start = UBERON_0003663, <br>   ontology_term_id_end = UBERON_0014892

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.ontology_term_transitive_closure import OntologyTermTransitiveClosure
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    ontology_term_id_start = 'ontology_term_id_start_example' # str | 
    ontology_term_id_end = 'ontology_term_id_end_example' # str | 

    try:
        api_response = await api_instance.ontology_term_transitive_closure(ontology_term_id_start, ontology_term_id_end)
        print("The response of AsyncIgvfCatalogApi->ontology_term_transitive_closure:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->ontology_term_transitive_closure: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ontology_term_id_start** | **str**|  | 
 **ontology_term_id_end** | **str**|  | 

### Return type

[**OntologyTermTransitiveClosure**](OntologyTermTransitiveClosure.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pathways**
> List[Pathway] pathways(id=id, name=name, is_in_disease=is_in_disease, name_aliases=name_aliases, is_top_level_pathway=is_top_level_pathway, disease_ontology_terms=disease_ontology_terms, biological_process=biological_process, organism=organism, page=page, limit=limit)

Retrieve pathways from Reactome.<br>   Example: id = R-HSA-164843, <br>   name = 2-LTR circle formation, <br>   is_in_disease = true. <br>   name_aliases = 2-LTR circle formation, <br>   is_top_level_pathway = true. <br>   disease_ontology_terms = DOID_526, <br>   biological_process = GO_0006015. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.pathway import Pathway
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    id = 'id_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    is_in_disease = True # bool |  (optional)
    name_aliases = 'name_aliases_example' # str |  (optional)
    is_top_level_pathway = True # bool |  (optional)
    disease_ontology_terms = 'disease_ontology_terms_example' # str |  (optional)
    biological_process = 'biological_process_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.pathways(id=id, name=name, is_in_disease=is_in_disease, name_aliases=name_aliases, is_top_level_pathway=is_top_level_pathway, disease_ontology_terms=disease_ontology_terms, biological_process=biological_process, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->pathways:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->pathways: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **is_in_disease** | **bool**|  | [optional] 
 **name_aliases** | **str**|  | [optional] 
 **is_top_level_pathway** | **bool**|  | [optional] 
 **disease_ontology_terms** | **str**|  | [optional] 
 **biological_process** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[Pathway]**](Pathway.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pathways_from_genes**
> List[GenesFromPathways] pathways_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve pathways from genes.<br>   Set verbose = true to retrieve full info on the pathways and genes. <br>   At least one of these fields is required: gene_id, hgnc_id, gene_name, synonym, region. <br>   Example: gene_id = ENSG00000183840, <br>   hgnc_id = HGNC:4496, <br>   gene_name = GPR39, <br>   synonym = ZnR, <br>   region = chr16:30114104-30123506. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_pathways import GenesFromPathways
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.pathways_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->pathways_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->pathways_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromPathways]**](GenesFromPathways.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pathways_from_pathways**
> List[PathwaysFromPathways] pathways_from_pathways(pathway_id=pathway_id, pathway_name=pathway_name, name_aliases=name_aliases, disease_ontology_terms=disease_ontology_terms, biological_process=biological_process, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve related pathway pairs from Reactome. <br>   Set verbose = true to retrieve full info on the pathway pairs. <br>   At least one of these fields is required: pathway_id, pathway_name, or name_aliases. <br>   Example: pathway_id = R-HSA-164843, <br>   pathway_name = 2-LTR circle formation, <br>   name_aliases = 2-LTR circle formation, <br>   disease_ontology_terms = DOID_526, <br>   biological_process = GO_0006015. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.pathways_from_pathways import PathwaysFromPathways
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    pathway_id = 'pathway_id_example' # str |  (optional)
    pathway_name = 'pathway_name_example' # str |  (optional)
    name_aliases = 'name_aliases_example' # str |  (optional)
    disease_ontology_terms = 'disease_ontology_terms_example' # str |  (optional)
    biological_process = 'biological_process_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.pathways_from_pathways(pathway_id=pathway_id, pathway_name=pathway_name, name_aliases=name_aliases, disease_ontology_terms=disease_ontology_terms, biological_process=biological_process, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->pathways_from_pathways:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->pathways_from_pathways: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pathway_id** | **str**|  | [optional] 
 **pathway_name** | **str**|  | [optional] 
 **name_aliases** | **str**|  | [optional] 
 **disease_ontology_terms** | **str**|  | [optional] 
 **biological_process** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[PathwaysFromPathways]**](PathwaysFromPathways.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **phenotypes_from_coding_variants**
> List[CodingVariantsFromPhenotypes] phenotypes_from_coding_variants(coding_variant_name=coding_variant_name, hgvsp=hgvsp, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, transcript_id=transcript_id, method=method, files_fileset=files_fileset, page=page, limit=limit)

Retrieve phenotypes associated with the query coding variant.<br>     At least one of these fields is required: coding_variant_name, hgvsp, uniprot_name, gene_name, amino_acid_position, transcript_id, method, files_fileset. <br>     For MutPred2 results, the molecular mechanisms it predicts the substitution to disrupt are returned in property_scores. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="semi-qy2h">Arrayed semi-qY2H</button> <button class="method-example-tab" data-method-example-tab="dual-ipa">DUAL-IPA</button> <button class="method-example-tab" data-method-example-tab="esm-1v">ESM-1v</button> <button class="method-example-tab" data-method-example-tab="mutpred2">MutPred2</button> <button class="method-example-tab" data-method-example-tab="sge">SGE</button> <button class="method-example-tab" data-method-example-tab="vamp-seq">VAMP-seq</button> <button class="method-example-tab" data-method-example-tab="variant-painting">Variant painting via fluorescence</button> </div> <div class="method-example-panel is-active" data-method-example-panel="semi-qy2h"> <strong>Arrayed semi-qY2H:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = ACSF3_ENST00000317447_p.Arg10Trp_c.28C-T</li> <li>method = Arrayed semi-qY2H</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = ACSF3</li> <li>method = Arrayed semi-qY2H</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="dual-ipa"> <strong>DUAL-IPA:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = ACSF3_ENST00000317447_p.Ala17Pro_c.49G-C</li> <li>method = DUAL-IPA</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = ACSF3</li> <li>method = DUAL-IPA</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="esm-1v"> <strong>ESM-1v:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = A1BG_ENST00000263100_p.Ala118Asn_c.352_353delinsAA</li> <li>method = ESM-1v</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = A1BG</li> <li>method = ESM-1v</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="mutpred2"> <strong>MutPred2:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = A1BG_ENST00000263100_p.Ala118Arg_c.352_353delinsCG</li> <li>method = MutPred2</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = A1BG</li> <li>method = MutPred2</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sge"> <strong>SGE:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = BRCA2_ENST00000380152__NC_000013.11:g.32319075A-C_splicing</li> <li>method = SGE</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = BRCA2</li> <li>method = SGE</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="vamp-seq"> <strong>VAMP-seq:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = CYP2C19_ENST00000371321_p.Ala103=_c.309T-G</li> <li>method = VAMP-seq</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = CYP2C19</li> <li>method = VAMP-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="variant-painting"> <strong>Variant painting via fluorescence:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = LITAF_ENST00000622633_p.Pro135Thr_c.403C-A</li> <li>method = Variant painting via fluorescence</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = LITAF</li> <li>method = Variant painting via fluorescence</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variants_from_phenotypes import CodingVariantsFromPhenotypes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    coding_variant_name = 'coding_variant_name_example' # str |  (optional)
    hgvsp = 'hgvsp_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    amino_acid_position = 3.4 # float |  (optional)
    transcript_id = 'transcript_id_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.phenotypes_from_coding_variants(coding_variant_name=coding_variant_name, hgvsp=hgvsp, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, transcript_id=transcript_id, method=method, files_fileset=files_fileset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->phenotypes_from_coding_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->phenotypes_from_coding_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coding_variant_name** | **str**|  | [optional] 
 **hgvsp** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **amino_acid_position** | **float**|  | [optional] 
 **transcript_id** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[CodingVariantsFromPhenotypes]**](CodingVariantsFromPhenotypes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **phenotypes_from_genomic_elements**
> List[GenomicElementsFromPhenotypes] phenotypes_from_genomic_elements(region=region, files_fileset=files_fileset, phenotype_id=phenotype_id, phenotype_name=phenotype_name, method=method, significant=significant, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve phenotype associations for perturbed genomic elements.<br>     At least one filter is required: region (chr:start-end; maximum length: 10kb), files_fileset, phenotype_id, phenotype_name, or method.     Set significant=true to return only significant associations.     Set verbose=true to expand both the genomic element and phenotype records.     Pagination is 0-based; maximum page size is 500.<br><br><div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="crispr-screen">CRISPR screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>Query by genomic element region</strong>  <ul> <li>region = chr1:101174581-101175330</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>Cell migration screen</strong>  <ul> <li>phenotype_name = cell migration</li> <li>files_fileset = IGVFFI5135QZCS</li> </ul> </div> <div class="method-query-example"> <strong>K562 proliferation screen</strong>  <ul> <li>phenotype_name = cell population proliferation</li> <li>files_fileset = IGVFFI4336LSYJ</li> </ul> </div> <div class="method-query-example"> <strong>Significant proliferation associations</strong>  <ul> <li>phenotype_id = GO_0008283</li> <li>significant = true</li> <li>verbose = true</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genomic_elements_from_phenotypes import GenomicElementsFromPhenotypes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    phenotype_id = 'phenotype_id_example' # str |  (optional)
    phenotype_name = 'phenotype_name_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.phenotypes_from_genomic_elements(region=region, files_fileset=files_fileset, phenotype_id=phenotype_id, phenotype_name=phenotype_name, method=method, significant=significant, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->phenotypes_from_genomic_elements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->phenotypes_from_genomic_elements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **phenotype_id** | **str**|  | [optional] 
 **phenotype_name** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenomicElementsFromPhenotypes]**](GenomicElementsFromPhenotypes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **phenotypes_from_variants**
> List[VariantsFromPhenotypesItem] phenotypes_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, phenotype_id=phenotype_id, neg_log10_pvalue=neg_log10_pvalue, method=method, label=label, var_class=var_class, organism=organism, verbose=verbose, page=page, limit=limit, files_fileset=files_fileset)

Retrieve variant-trait pairs from GWAS, SGE, cV2F, and CRISPR screens by variants.<br>     Filters on phenotype ontology id can be used together.<br>     The following parameters can be used to set thresholds on -log10 p_value: gt (>), gte (>=), lt (<), lte (<=). neg_log10_pvalue is only populated for GWAS records; it does not filter out SGE, cV2F, or CRISPR screen edges, which have no p-value field.<br>     Set verbose = true to retrieve full info on the studies.<br>     At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, region, method, or files_fileset. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="gwas">GWAS</button> <button class="method-example-tab" data-method-example-tab="sge">SGE</button> <button class="method-example-tab" data-method-example-tab="cv2f">cV2F</button> <button class="method-example-tab" data-method-example-tab="crispr-screen">CRISPR screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="gwas"> <strong>GWAS:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000001.11:5277210:G:A</li> <li>neg_log10_pvalue = gte:5</li> <li>method = GWAS</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr1:5270008-5277214</li> <li>method = GWAS</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sge"> <strong>SGE:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000007.14:152660654:T:A</li> <li>method = SGE</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr7:152655654-152664654</li> <li>method = SGE</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="cv2f"> <strong>cV2F:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000001.11:91420:T:C</li> <li>method = cV2F</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr1:91418-91424</li> <li>method = cV2F</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000019.10:11105332:TGC:CGG</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr19:11105000-11106000</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI2014OOZP</li> <li>method = CRISPR screen</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_from_phenotypes_item import VariantsFromPhenotypesItem
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    phenotype_id = 'phenotype_id_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    var_class = 'var_class_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)

    try:
        api_response = await api_instance.phenotypes_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, phenotype_id=phenotype_id, neg_log10_pvalue=neg_log10_pvalue, method=method, label=label, var_class=var_class, organism=organism, verbose=verbose, page=page, limit=limit, files_fileset=files_fileset)
        print("The response of AsyncIgvfCatalogApi->phenotypes_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->phenotypes_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **phenotype_id** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **var_class** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 

### Return type

[**List[VariantsFromPhenotypesItem]**](VariantsFromPhenotypesItem.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **predictions_from_variants**
> List[PredictionsFromVariants] predictions_from_variants(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, files_fileset=files_fileset, method=method, limit=limit, page=page)

Retrieve element gene predictions associated with a given variant.<br>   At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, or files_filesets. <br>   Example: variant_id = NC_000001.11:976214:A:G, <br>   hgvs = NC_000001.11:g.976215A>G,<br>   spdi = NC_000001.11:976214:A:G, <br>   rsid = rs7417106, <br>   ca_id = CA507079, <br>   files_filesets = ENCFF103XRK. <br>   The limit parameter controls the page size and can not exceed 300. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.predictions_from_variants import PredictionsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    limit = 56 # int |  (optional)
    page = 0 # int |  (optional) (default to 0)

    try:
        api_response = await api_instance.predictions_from_variants(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, files_fileset=files_fileset, method=method, limit=limit, page=page)
        print("The response of AsyncIgvfCatalogApi->predictions_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->predictions_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **limit** | **int**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]

### Return type

[**List[PredictionsFromVariants]**](PredictionsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins**
> List[Protein] proteins(protein_id=protein_id, name=name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, page=page, limit=limit)

Retrieve proteins.<br>   Protein IDs support the following formats: ENSP00000384707.1 or ENSP00000384707 (Ensembl IDs) or P49711-2 (Uniprot ids)<br>   Example: protein_id = ENSP00000384707, <br>   name = CTCF, <br>   uniprot_name = CTCF_HUMAN, <br>   uniprot_full_name = Transcriptional repressor CTCF, <br>   dbxrefs = P49711, <br>   organism = Homo sapiens. <br>   The limit parameter controls the page size and can not exceed 50. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.protein import Protein
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins(protein_id=protein_id, name=name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[Protein]**](Protein.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins_from_complexes**
> List[ComplexesFromProteins] proteins_from_complexes(complex_id=complex_id, complex_name=complex_name, description=description, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve protein participants for complexes. Each record includes complex and protein.<br>   Set verbose = true to retrieve full info on the complex and protein.<br>   Example: complex_id = CPX-9, <br>   complex_name = SMAD2, <br>   description = phosphorylation.<br>   The limit parameter controls the page size and can not exceed 50. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.complexes_from_proteins import ComplexesFromProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    complex_id = 'complex_id_example' # str |  (optional)
    complex_name = 'complex_name_example' # str |  (optional)
    description = 'description_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins_from_complexes(complex_id=complex_id, complex_name=complex_name, description=description, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins_from_complexes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins_from_complexes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **complex_id** | **str**|  | [optional] 
 **complex_name** | **str**|  | [optional] 
 **description** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[ComplexesFromProteins]**](ComplexesFromProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins_from_genes**
> List[GenesFromProteins] proteins_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve proteins from genes.<br>   Set verbose = true to retrieve full info on the proteins. <br>   At least one of these fields is required: gene_id, hgnc_id, gene_name, synonym, region. <br>   Example: gene_name = ATF3, <br>   synonym = CKLF, <br>   region = chr3:193593143-193697811, <br>   gene_id = ENSG00000170558 (Ensembl ID), <br>   hgnc_id = HGNC:13723. <br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_proteins import GenesFromProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromProteins]**](GenesFromProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins_from_motifs**
> List[MotifsFromProteins] proteins_from_motifs(tf_name=tf_name, source=source, files_fileset=files_fileset, method=method, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve proteins and complexes for motifs.<br>     Set verbose = true to retrieve full info on the proteins and complexes.<br>     method can be either HOCOMOCO or SEMpl; if not provided, both methods are searched. <br>     The limit parameter controls the page size and can not exceed 1000. <br>     Pagination is 0-based. <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="hocomoco">HOCOMOCO</button> <button class="method-example-tab" data-method-example-tab="sempl">SEMpl</button> </div> <div class="method-example-panel is-active" data-method-example-panel="hocomoco"> <strong>HOCOMOCO:</strong> <div class="method-query-example"> <strong>query by tf_name</strong>  <ul> <li>tf_name = ATF1_HUMAN</li> <li>source = HOCOMOCOv11</li> <li>method = HOCOMOCO</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI1626MMBD</li> <li>method = HOCOMOCO</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sempl"> <strong>SEMpl:</strong> <div class="method-query-example"> <strong>query by tf_name</strong>  <ul> <li>tf_name = AHR</li> <li>method = SEMpl</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI5279OTVZ</li> <li>method = SEMpl</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.motifs_from_proteins import MotifsFromProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    tf_name = 'tf_name_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins_from_motifs(tf_name=tf_name, source=source, files_fileset=files_fileset, method=method, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins_from_motifs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins_from_motifs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tf_name** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[MotifsFromProteins]**](MotifsFromProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins_from_transcripts**
> List[ProteinsFromTranscripts] proteins_from_transcripts(transcript_id=transcript_id, region=region, transcript_type=transcript_type, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve proteins from transcripts.<br>     Set verbose = true to retrieve full info on the proteins.<br>     At least one of these fields is required: transcript_id, region or transcript_type. <br>     Example: transcript_id = ENST00000264010, <br>     region = chr16:67562500-67640000, <br>     transcript_type = protein_coding, <br>     organism = Homo sapiens, <br>     transcript_id = ENST00000401394 (Ensembl ID). <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.proteins_from_transcripts import ProteinsFromTranscripts
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    transcript_id = 'transcript_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    transcript_type = 'transcript_type_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins_from_transcripts(transcript_id=transcript_id, region=region, transcript_type=transcript_type, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins_from_transcripts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins_from_transcripts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcript_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **transcript_type** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[ProteinsFromTranscripts]**](ProteinsFromTranscripts.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins_from_variants**
> List[ProteinsFromVariants] proteins_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, label=label, source=source, method=method, files_fileset=files_fileset, name=name, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve allele-specific transcription factor binding events from ADASTRA in cell type-specific context, <br>     allele-specific transcription factor binding events from GVATdb, pQTL from UKB by querying variants, and predicted allele specific binding from SEMpl.<br>     Set verbose = true to retrieve full info on the variant-transcription factor pairs, and ontology terms of the cell types.<br>     At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, region, method, or files_fileset. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="adastra">ADASTRA</button> <button class="method-example-tab" data-method-example-tab="gvatdb">GVATdb</button> <button class="method-example-tab" data-method-example-tab="semvar">SEMVAR</button> <button class="method-example-tab" data-method-example-tab="pqtl">pQTL</button> </div> <div class="method-example-panel is-active" data-method-example-panel="adastra"> <strong>ADASTRA:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>variant_id = NC_000005.10:59317579:G:T</li> <li>method = ADASTRA</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr5:150575301-150575304</li> <li>method = ADASTRA</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="gvatdb"> <strong>GVATdb:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>variant_id = NC_000010.11:112626979:C:T</li> <li>method = GVATdb</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr10:112626978-112626982</li> <li>method = GVATdb</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="semvar"> <strong>SEMVAR:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000001.11:100091094:A:C</li> <li>method = SEMVAR</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr1:100091093-100091097</li> <li>method = SEMVAR</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="pqtl"> <strong>pQTL:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>spdi = NC_000002.12:27508072:T:C</li> <li>method = pQTL</li> </ul> </div> <div class="method-query-example"> <strong>query by region</strong>  <ul> <li>region = chr2:27508070-27508074</li> <li>method = pQTL</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.proteins_from_variants import ProteinsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins_from_variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, label=label, source=source, method=method, files_fileset=files_fileset, name=name, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins_from_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins_from_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[ProteinsFromVariants]**](ProteinsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins_proteins**
> List[ProteinsProteins19] proteins_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, associated_protein_id=associated_protein_id, associated_protein_name=associated_protein_name, associated_uniprot_name=associated_uniprot_name, associated_uniprot_full_name=associated_uniprot_full_name, associated_dbxrefs=associated_dbxrefs, pmid=pmid, detection_method=detection_method, interaction_type=interaction_type, label=label, method=method, source=source, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve protein-protein interactions.<br>   Set verbose = true to retrieve full info on the proteins. <br>   Protein IDs support the following formats: ENSP00000384707.1 or ENSP00000384707 (Ensembl IDs) or P49711-2 (Uniprot ids)<br>   Example: protein_id = ENSP00000384707.1, <br>   protein_name = CTCF, <br>   uniprot_name = CTCF_HUMAN, <br>   uniprot_full_name = Transcriptional repressor CTCF, <br>   dbxrefs = P49711, <br>   detection_method = affinity chromatography technology, <br>   interaction_type = physical association, <br>   pmid = 28514442, <br>   associated_protein_id = ENSP00000428899, <br>   associated_protein_name = TNPO1, <br>   associated_uniprot_name = TNPO1_HUMAN, <br>   associated_uniprot_full_name = Transportin-1, <br>   associated_dbxrefs = DIP-29335N, <br>   label = affinity chromatography technology, <br>   method = physical association, <br>   source = BioGRID, <br>   files_fileset = IGVFFI4317VDGK, <br>   organism = Homo sapiens. <br>   The limit parameter controls the page size and can not exceed 250. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.proteins_proteins19 import ProteinsProteins19
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    associated_protein_id = 'associated_protein_id_example' # str |  (optional)
    associated_protein_name = 'associated_protein_name_example' # str |  (optional)
    associated_uniprot_name = 'associated_uniprot_name_example' # str |  (optional)
    associated_uniprot_full_name = 'associated_uniprot_full_name_example' # str |  (optional)
    associated_dbxrefs = 'associated_dbxrefs_example' # str |  (optional)
    pmid = 'pmid_example' # str |  (optional)
    detection_method = 'detection_method_example' # str |  (optional)
    interaction_type = 'interaction_type_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, associated_protein_id=associated_protein_id, associated_protein_name=associated_protein_name, associated_uniprot_name=associated_uniprot_name, associated_uniprot_full_name=associated_uniprot_full_name, associated_dbxrefs=associated_dbxrefs, pmid=pmid, detection_method=detection_method, interaction_type=interaction_type, label=label, method=method, source=source, files_fileset=files_fileset, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **associated_protein_id** | **str**|  | [optional] 
 **associated_protein_name** | **str**|  | [optional] 
 **associated_uniprot_name** | **str**|  | [optional] 
 **associated_uniprot_full_name** | **str**|  | [optional] 
 **associated_dbxrefs** | **str**|  | [optional] 
 **pmid** | **str**|  | [optional] 
 **detection_method** | **str**|  | [optional] 
 **interaction_type** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[ProteinsProteins19]**](ProteinsProteins19.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **proteins_proteins_from_coding_variants**
> List[CodingVariantsFromProteinsProteins] proteins_proteins_from_coding_variants(coding_variant_name=coding_variant_name, hgvsp=hgvsp, protein_id=protein_id, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, alt_amino_acid=alt_amino_acid, transcript_id=transcript_id, associated_protein_id=associated_protein_id, associated_protein_name=associated_protein_name, associated_uniprot_name=associated_uniprot_name, associated_dbxrefs=associated_dbxrefs, method=method, files_fileset=files_fileset, consensus_score=consensus_score, wt_consensus_score=wt_consensus_score, log2_fc=log2_fc, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve protein-protein interactions (PPI) tested against a coding variant, from Vidal-lab arrayed semi-qY2H assays. consensus_score/wt_consensus_score are arrayed semi-qY2H interaction scores for the variant and reference PPI; log2FC is their log2 fold change.<br>     At least one of these fields is required: coding_variant_name, hgvsp, protein_id, uniprot_name, gene_name, amino_acid_position, alt_amino_acid, transcript_id. Optionally narrow to a specific interaction partner with associated_protein_id, associated_protein_name, associated_uniprot_name, or associated_dbxrefs. consensus_score, wt_consensus_score, and log2FC accept gt:, gte:, lt:, lte:.<br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="semi-qy2h">Arrayed semi-qY2H</button> </div> <div class="method-example-panel is-active" data-method-example-panel="semi-qy2h"> <strong>Arrayed semi-qY2H:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>coding_variant_name = ACSF3_ENST00000317447_p.Pro243Leu_c.728C-T</li> <li>method = Arrayed semi-qY2H</li> </ul> </div> <div class="method-query-example"> <strong>Narrowed to a specific interaction partner</strong>  <ul> <li>coding_variant_name = ACSF3_ENST00000317447_p.Pro243Leu_c.728C-T</li> <li>associated_protein_name = KRT40</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_name = ACSF3</li> <li>method = Arrayed semi-qY2H</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.coding_variants_from_proteins_proteins import CodingVariantsFromProteinsProteins
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    coding_variant_name = 'coding_variant_name_example' # str |  (optional)
    hgvsp = 'hgvsp_example' # str |  (optional)
    protein_id = 'protein_id_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    amino_acid_position = 'amino_acid_position_example' # str |  (optional)
    alt_amino_acid = 'alt_amino_acid_example' # str |  (optional)
    transcript_id = 'transcript_id_example' # str |  (optional)
    associated_protein_id = 'associated_protein_id_example' # str |  (optional)
    associated_protein_name = 'associated_protein_name_example' # str |  (optional)
    associated_uniprot_name = 'associated_uniprot_name_example' # str |  (optional)
    associated_dbxrefs = 'associated_dbxrefs_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    consensus_score = 'consensus_score_example' # str |  (optional)
    wt_consensus_score = 'wt_consensus_score_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.proteins_proteins_from_coding_variants(coding_variant_name=coding_variant_name, hgvsp=hgvsp, protein_id=protein_id, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, alt_amino_acid=alt_amino_acid, transcript_id=transcript_id, associated_protein_id=associated_protein_id, associated_protein_name=associated_protein_name, associated_uniprot_name=associated_uniprot_name, associated_dbxrefs=associated_dbxrefs, method=method, files_fileset=files_fileset, consensus_score=consensus_score, wt_consensus_score=wt_consensus_score, log2_fc=log2_fc, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->proteins_proteins_from_coding_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->proteins_proteins_from_coding_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coding_variant_name** | **str**|  | [optional] 
 **hgvsp** | **str**|  | [optional] 
 **protein_id** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **amino_acid_position** | **str**|  | [optional] 
 **alt_amino_acid** | **str**|  | [optional] 
 **transcript_id** | **str**|  | [optional] 
 **associated_protein_id** | **str**|  | [optional] 
 **associated_protein_name** | **str**|  | [optional] 
 **associated_uniprot_name** | **str**|  | [optional] 
 **associated_dbxrefs** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **consensus_score** | **str**|  | [optional] 
 **wt_consensus_score** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[CodingVariantsFromProteinsProteins]**](CodingVariantsFromProteinsProteins.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **qtl_summary_endpoint**
> List[QtlSummaryEndpoint] qtl_summary_endpoint(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, page=page, limit=limit, files_fileset=files_fileset)

Retrieve a summary of associated genes from GTEx eQTLs & splice QTLs by internal variant ids.<br>     Example: <br>     variant_id = NC_000001.11:40242002:G:A,<br>     spdi = NC_000001.11:40242002:G:A,<br>     hgvs = NC_000001.11:g.40242003G>A,<br>     ca_id = CA16051554,<br>     files_fileset = IGVFFI9602ILPC.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.qtl_summary_endpoint import QtlSummaryEndpoint
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)

    try:
        api_response = await api_instance.qtl_summary_endpoint(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, page=page, limit=limit, files_fileset=files_fileset)
        print("The response of AsyncIgvfCatalogApi->qtl_summary_endpoint:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->qtl_summary_endpoint: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 

### Return type

[**List[QtlSummaryEndpoint]**](QtlSummaryEndpoint.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **qtls**
> List[Qtls] qtls(gene_id=gene_id, gene_name=gene_name, variant_id=variant_id, spdi=spdi, rsid=rsid, ca_id=ca_id, region=region, biological_context=biological_context, method=method, source=source, organism=organism, page=page, limit=limit)

Retrieve QTLs from gene, variant, or region.<br>     Define exactly one query type: gene (gene_id or gene_name), variant (variant_id, spdi, rsid, or ca_id), or region.<br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="eqtl">eQTL</button> <button class="method-example-tab" data-method-example-tab="spliceqtl">spliceQTL</button> <button class="method-example-tab" data-method-example-tab="pqtl">pQTL</button> <button class="method-example-tab" data-method-example-tab="caqtl">caQTL</button> </div> <div class="method-example-panel is-active" data-method-example-panel="eqtl"> <strong>eQTL:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>spdi = NC_000001.11:40241653:TGAA:TGAAATTGAA</li> <li>method = eQTL</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>gene_id = ENSG00000259943</li> <li>method = eQTL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="spliceqtl"> <strong>spliceQTL:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>variant_id = NC_000001.11:898757:AAAAAA:AAAAAAA</li> <li>method = spliceQTL</li> </ul> </div> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000131236</li> <li>method = spliceQTL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="pqtl"> <strong>pQTL:</strong> <div class="method-query-example"> <strong>query by variant identifier</strong>  <ul> <li>variant_id = NC_000002.12:27508072:T:C</li> <li>method = pQTL</li> </ul> </div> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000084734</li> <li>method = pQTL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="caqtl"> <strong>caQTL:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>variant_id = NC_000001.11:40241653:TGAA:TGAAATTGAA</li> <li>method = caQTL</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>region = chr1:40232650-40241654</li> <li>method = caQTL</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.qtls import Qtls
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    spdi = 'spdi_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.qtls(gene_id=gene_id, gene_name=gene_name, variant_id=variant_id, spdi=spdi, rsid=rsid, ca_id=ca_id, region=region, biological_context=biological_context, method=method, source=source, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->qtls:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->qtls: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **spdi** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[Qtls]**](Qtls.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **studies**
> List[Study] studies(study_id=study_id, pmid=pmid, files_fileset=files_fileset, page=page)

Retrieve studies from GWAS. <br>   Example: study_id = GCST007798, <br>   pmid = 30929738, <br>   files_fileset = IGVFFI1309WDQG. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.study import Study
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    study_id = 'study_id_example' # str |  (optional)
    pmid = 'pmid_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)

    try:
        api_response = await api_instance.studies(study_id=study_id, pmid=pmid, files_fileset=files_fileset, page=page)
        print("The response of AsyncIgvfCatalogApi->studies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->studies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **study_id** | **str**|  | [optional] 
 **pmid** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]

### Return type

[**List[Study]**](Study.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **transcripts**
> List[Transcript] transcripts(transcript_id=transcript_id, region=region, transcript_type=transcript_type, organism=organism, page=page, limit=limit, refseq_transcript_id=refseq_transcript_id)

Retrieve transcripts. <br>   Example: region = chr20:9537369-9839076, <br>   transcript_type = protein_coding, <br>   transcript_id = ENST00000443707 (Ensembl ids), <br>   refseq_transcript_id = NM_177990.4, <br>   organism = Homo sapiens. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.transcript import Transcript
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    transcript_id = 'transcript_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    transcript_type = 'transcript_type_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)
    refseq_transcript_id = 'refseq_transcript_id_example' # str |  (optional)

    try:
        api_response = await api_instance.transcripts(transcript_id=transcript_id, region=region, transcript_type=transcript_type, organism=organism, page=page, limit=limit, refseq_transcript_id=refseq_transcript_id)
        print("The response of AsyncIgvfCatalogApi->transcripts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->transcripts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcript_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **transcript_type** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 
 **refseq_transcript_id** | **str**|  | [optional] 

### Return type

[**List[Transcript]**](Transcript.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **transcripts_from_genes**
> List[GenesFromTranscripts] transcripts_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve transcripts from genes.<br>     Set verbose = true to retrieve full info on the transcripts.<br>     At least one of these fields is required: gene_id, hgnc_id, gene_name, synonym, region. <br>     Example: gene_name = ATF3, <br>     hgnc_id = HGNC:28208, <br>     synonym = CKLF, <br>     region = chr3:193593143-193697811, <br>     organism = Homo sapiens, <br>     gene_id = ENSG00000187642 (Ensembl ids). <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_transcripts import GenesFromTranscripts
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.transcripts_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->transcripts_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->transcripts_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromTranscripts]**](GenesFromTranscripts.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **transcripts_from_proteins**
> List[ProteinsFromTranscripts] transcripts_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve transcripts from proteins.<br>     Set verbose = true to retrieve full info on the transcripts.<br>     Protein IDs support the following formats: ENSP00000384707.1 or ENSP00000384707 (Ensembl IDs) or P49711-2 (Uniprot ids)<br>     Example: protein_name = CTCF, <br>     uniprot_name = CTCF_HUMAN, <br>     uniprot_full_name = Transcriptional repressor CTCF, <br>     dbxrefs = P49711, <br>     protein_id = ENSP00000384707, <br>     organism = Homo sapiens. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.proteins_from_transcripts import ProteinsFromTranscripts
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.transcripts_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->transcripts_from_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->transcripts_from_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[ProteinsFromTranscripts]**](ProteinsFromTranscripts.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variant_by_frequency_source**
> List[SequenceVariant] variant_by_frequency_source(source, spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, region=region, gencode_category=gencode_category, minimum_af=minimum_af, maximum_af=maximum_af, organism=organism, page=page, limit=limit)

Retrieve genetic variants within a genomic region by frequencies.<br>   Source is required. <br>    Example: region = chr3:186741137-186742238 (maximum length: 10kb), <br>    source = bravo_af, <br>    GENCODE_category = coding (or noncoding), <br>    spdi = NC_000003.12:186741142:G:A, <br>    hgvs = NC_000003.12:g.186741143G>A, <br>    rsid = rs1720801112, <br>    ca_id = CA739473472, <br>    minimum_af: 0, <br>    maximum_af:0.8. <br>    Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.sequence_variant import SequenceVariant
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    source = 'source_example' # str | 
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    gencode_category = 'gencode_category_example' # str |  (optional)
    minimum_af = 0 # float |  (optional) (default to 0)
    maximum_af = 1 # float |  (optional) (default to 1)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variant_by_frequency_source(source, spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, region=region, gencode_category=gencode_category, minimum_af=minimum_af, maximum_af=maximum_af, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variant_by_frequency_source:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variant_by_frequency_source: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **source** | **str**|  | 
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **gencode_category** | **str**|  | [optional] 
 **minimum_af** | **float**|  | [optional] [default to 0]
 **maximum_af** | **float**|  | [optional] [default to 1]
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[SequenceVariant]**](SequenceVariant.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variant_summary**
> VariantSummary variant_summary(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, igvf_only=igvf_only)

Retrieve genetic variants summary.<br>    Example: variant_id = NC_000020.11:3658947:A:G, <br>    spdi = NC_000020.11:3658947:A:G, <br>    hgvs = NC_000020.11:g.3658948A>G. <br>    ca_id = CA739473472. <br>    The response includes an "annotations" field summarizing everything known about the variant across genes, drugs, proteins, diseases, phenotypes, biosamples and genomic elements: for each data type, a total edge count and a breakdown of counts by method and biological context (when available). <br>    Set igvf_only = true to restrict the "annotations" counts to records sourced from IGVF only.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variant_summary import VariantSummary
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    igvf_only = false # str |  (optional) (default to false)

    try:
        api_response = await api_instance.variant_summary(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, igvf_only=igvf_only)
        print("The response of AsyncIgvfCatalogApi->variant_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variant_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **igvf_only** | **str**|  | [optional] [default to false]

### Return type

[**VariantSummary**](VariantSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants**
> List[SequenceVariant] variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, gencode_category=gencode_category, mouse_strain=mouse_strain, organism=organism, page=page, limit=limit)

Retrieve genetic variants.<br>   Example: organism = Homo sapiens or Mus musculus.<br>   mouse_strain = CAST_EiJ (only for mouse variants). <br>   The examples below are specific to Homo sapiens: <br>   region = chr1:1157520-1158189 (maximum length: 10kb), <br>   GENCODE_category = coding or noncoding (only for human variants), <br>   rsid = rs58658771,  <br>   spdi = NC_000020.11:3658947:A:G, <br>   hgvs = NC_000020.11:g.3658948A>G, <br>   ca_id = CA739473472, <br>   variant_id = NC_000020.11:3658947:A:G. <br>   The limit parameter controls the page size and can not exceed 500. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.sequence_variant import SequenceVariant
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    gencode_category = 'gencode_category_example' # str |  (optional)
    mouse_strain = 'mouse_strain_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, gencode_category=gencode_category, mouse_strain=mouse_strain, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **gencode_category** | **str**|  | [optional] 
 **mouse_strain** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[SequenceVariant]**](SequenceVariant.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_alleles**
> List[List[VariantsAllelesElement]] variants_alleles(region)

Retrieve GNOMAD alleles for variants in a given region.<br>    Example: region = chr1:1157520-1158520 (maximum length: 10kb).<br>    Region limit: 1kb pairs.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_alleles_element import VariantsAllelesElement
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str | 

    try:
        api_response = await api_instance.variants_alleles(region)
        print("The response of AsyncIgvfCatalogApi->variants_alleles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_alleles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | 

### Return type

**List[List[VariantsAllelesElement]]**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_biosamples**
> List[BiosamplesFromVariants] variants_from_biosamples(biosample_id=biosample_id, biosample_name=biosample_name, files_fileset=files_fileset, method=method, element_id=element_id, significant=significant, gene_id=gene_id, gene_name=gene_name, phenotype_id=phenotype_id, phenotype_name=phenotype_name, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve data from STARR-seq, BlueSTARR, MPRA, and ColocBoost for a given biosample. Set organism = Mus musculus for mouse MPRA sequences (GRCm39); the default is Homo sapiens (GRCh38).<br>     At least one of these fields is required: biosample_id or biosample_name. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="mpra">MPRA</button> <button class="method-example-tab" data-method-example-tab="starr-seq">STARR-seq</button> <button class="method-example-tab" data-method-example-tab="bluestarr">BlueSTARR</button> <button class="method-example-tab" data-method-example-tab="colocboost">ColocBoost</button> </div> <div class="method-example-panel is-active" data-method-example-panel="mpra"> <strong>MPRA:</strong> <div class="method-query-example"> <strong>human MPRA by biosample identifier</strong>  <ul> <li>organism = Homo sapiens</li> <li>biosample_id = EFO_0001182</li> <li>method = MPRA</li> <li>element_id = MPRA_chr1_1000079_1000279_GRCh38_plus_IGVFFI7321WGMD</li> <li>significant = true</li> </ul> </div> <div class="method-query-example"> <strong>mouse MPRA by biosample identifier</strong>  <ul> <li>organism = Mus musculus</li> <li>biosample_id = CLO_0008675</li> <li>files_fileset = IGVFFI5939ZOZQ</li> <li>method = MPRA</li> <li>verbose = true</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="starr-seq"> <strong>STARR-seq:</strong> <div class="method-query-example"> <strong>query by biosample identifier</strong>  <ul> <li>biosample_id = EFO_0002067</li> <li>method = STARR-seq</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="bluestarr"> <strong>BlueSTARR:</strong> <div class="method-query-example"> <strong>query by biosample identifier</strong>  <ul> <li>biosample_id = EFO_0002067</li> <li>method = BlueSTARR</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="colocboost"> <strong>ColocBoost:</strong> <div class="method-query-example"> <strong>query by biosample identifier</strong>  <ul> <li>biosample_id = UBERON_0001225</li> <li>method = ColocBoost</li> </ul> </div> <div class="method-query-example"> <strong>query by biosample identifier and gene (gene_name also accepted, e.g. gene_name = UBIAD1)</strong>  <ul> <li>biosample_id = UBERON_0001225</li> <li>method = ColocBoost</li> <li>gene_id = ENSG00000120942</li> </ul> </div> <div class="method-query-example"> <strong>query by biosample identifier and phenotype (phenotype_name also accepted, e.g. phenotype_name = c-reactive protein measurement)</strong>  <ul> <li>biosample_id = UBERON_0001225</li> <li>method = ColocBoost</li> <li>phenotype_id = EFO_0004458</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.biosamples_from_variants import BiosamplesFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    biosample_id = 'biosample_id_example' # str |  (optional)
    biosample_name = 'biosample_name_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    element_id = 'element_id_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    gene_id = 'gene_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    phenotype_id = 'phenotype_id_example' # str |  (optional)
    phenotype_name = 'phenotype_name_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_biosamples(biosample_id=biosample_id, biosample_name=biosample_name, files_fileset=files_fileset, method=method, element_id=element_id, significant=significant, gene_id=gene_id, gene_name=gene_name, phenotype_id=phenotype_id, phenotype_name=phenotype_name, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_biosamples:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_biosamples: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **biosample_id** | **str**|  | [optional] 
 **biosample_name** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **element_id** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **gene_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **phenotype_id** | **str**|  | [optional] 
 **phenotype_name** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[BiosamplesFromVariants]**](BiosamplesFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_coding_variants**
> List[VariantBasic] variants_from_coding_variants(coding_variant_name=coding_variant_name, hgvsp=hgvsp, protein_id=protein_id, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, alt_amino_acid=alt_amino_acid, transcript_id=transcript_id, page=page, limit=limit)

Retrieve variants associated with a coding variant.<br>     alt_amino_acid filters by the alternate amino acid at the given position (single-letter code, use * for stop codon). <br>     Example: coding_variant_name = SAMD7_ENST00000335556_p.Gly253Asp_c.758_759delinsAC, <br>     hgvsp = p.Gly253Asp, <br>     gene_name = SAMD7, <br>     protein_id = ENSP00000334668, <br>     uniprot_name = SAMD7_HUMAN, <br>     transcript_id = ENST00000335556, <br>     amino_acid_position = 253, <br>     alt_amino_acid = D, <br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variant_basic import VariantBasic
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    coding_variant_name = 'coding_variant_name_example' # str |  (optional)
    hgvsp = 'hgvsp_example' # str |  (optional)
    protein_id = 'protein_id_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    amino_acid_position = 'amino_acid_position_example' # str |  (optional)
    alt_amino_acid = 'alt_amino_acid_example' # str |  (optional)
    transcript_id = 'transcript_id_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_coding_variants(coding_variant_name=coding_variant_name, hgvsp=hgvsp, protein_id=protein_id, uniprot_name=uniprot_name, gene_name=gene_name, amino_acid_position=amino_acid_position, alt_amino_acid=alt_amino_acid, transcript_id=transcript_id, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_coding_variants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_coding_variants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coding_variant_name** | **str**|  | [optional] 
 **hgvsp** | **str**|  | [optional] 
 **protein_id** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **amino_acid_position** | **str**|  | [optional] 
 **alt_amino_acid** | **str**|  | [optional] 
 **transcript_id** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[VariantBasic]**](VariantBasic.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_diseases**
> List[DiseaseFromVariants] variants_from_diseases(disease_id=disease_id, disease_name=disease_name, assertion=assertion, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve variants and genes associated with the query disease from ClinGen. <br>   Either disease_id or disease_name is required. <br>   Example: disease_id = MONDO_0009861, <br>   disease_name = phenylketonuria, <br>   assertion = Pathogenic, <br>   pmid = 2574002. <br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.disease_from_variants import DiseaseFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    disease_id = 'disease_id_example' # str |  (optional)
    disease_name = 'disease_name_example' # str |  (optional)
    assertion = 'assertion_example' # str |  (optional)
    pmid = 'pmid_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_diseases(disease_id=disease_id, disease_name=disease_name, assertion=assertion, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_diseases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_diseases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **disease_id** | **str**|  | [optional] 
 **disease_name** | **str**|  | [optional] 
 **assertion** | **str**|  | [optional] 
 **pmid** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[DiseaseFromVariants]**](DiseaseFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_drugs**
> List[VariantsFromDrugs] variants_from_drugs(drug_id=drug_id, drug_name=drug_name, phenotype_categories=phenotype_categories, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve variants associated with the query drugs from pharmGKB.<br>   Set verbose = true to retrieve full info on the variants. <br>   Either drug_id or drug_name is required. <br>   Example: drug_id = PA448497, <br>   drug_name = aspirin, <br>   pmid = 20824505, <br>   phenotype_categories = Toxicity. <br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_from_drugs import VariantsFromDrugs
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    drug_id = 'drug_id_example' # str |  (optional)
    drug_name = 'drug_name_example' # str |  (optional)
    phenotype_categories = 'phenotype_categories_example' # str |  (optional)
    pmid = 'pmid_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_drugs(drug_id=drug_id, drug_name=drug_name, phenotype_categories=phenotype_categories, pmid=pmid, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_drugs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_drugs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drug_id** | **str**|  | [optional] 
 **drug_name** | **str**|  | [optional] 
 **phenotype_categories** | **str**|  | [optional] 
 **pmid** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[VariantsFromDrugs]**](VariantsFromDrugs.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_gene_proteins**
> List[GenesProteinsFromVariants] variants_from_gene_proteins(query, page=page, limit=limit)

Retrieve variants associated with genes or proteins that match a query. <br>   Example: query = ATF1.<br>   The limit parameter controls the page size and can not exceed 100. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_proteins_from_variants import GenesProteinsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    query = 'query_example' # str | 
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_gene_proteins(query, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_gene_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_gene_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **str**|  | 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesProteinsFromVariants]**](GenesProteinsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_genes**
> List[GenesFromVariants] variants_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, neg_log10_pvalue=neg_log10_pvalue, effect_size=effect_size, posterior_inclusion_probability=posterior_inclusion_probability, log2_fc=log2_fc, significant=significant, biosample_term=biosample_term, biological_context=biological_context, label=label, method=method, files_fileset=files_fileset, source=source, name=name, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve variant-gene pairs including eQTLs & splice QTLs from AFGR and eQTL Catalogue, and CRISPR screens from IGVF, by Ensembl gene ids.<br>     The following parameters can be used to set thresholds on -log10 p_value: gt (>), gte (>=), lt (<), lte (<=).<br>     Set verbose = true to retrieve full info on the corresponding variants and genes.<br>     At least one of these properties must be defined: gene_id, hgnc_id, gene_name, region, synonym, method, or files_fileset. <br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="eqtl">eQTL</button> <button class="method-example-tab" data-method-example-tab="spliceqtl">spliceQTL</button> <button class="method-example-tab" data-method-example-tab="variant-effects">Variant-EFFECTS</button> <button class="method-example-tab" data-method-example-tab="crispr-screen">CRISPR screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="eqtl"> <strong>eQTL:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>gene_id = ENSG00000187642</li> <li>neg_log10_pvalue = gte:24.5</li> <li>method = eQTL</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>synonym = PERM1</li> <li>method = eQTL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="spliceqtl"> <strong>spliceQTL:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>gene_id = ENSG00000188976</li> <li>neg_log10_pvalue = gt:45</li> <li>effect_size = gt:0.5</li> <li>method = spliceQTL</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>synonym = NOC2L</li> <li>method = spliceQTL</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="variant-effects"> <strong>Variant-EFFECTS:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>gene_id = ENSG00000108179</li> <li>neg_log10_pvalue = gt:13.1</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>synonym = PPIF</li> <li>method = CRISPR screen</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>query by gene identifier</strong>  <ul> <li>gene_id = ENSG00000177455</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>query by gene name</strong>  <ul> <li>gene_name = CD19</li> <li>method = CRISPR screen</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genes_from_variants import GenesFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    gene_id = 'gene_id_example' # str |  (optional)
    hgnc_id = 'hgnc_id_example' # str |  (optional)
    gene_name = 'gene_name_example' # str |  (optional)
    synonym = 'synonym_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    effect_size = 'effect_size_example' # str |  (optional)
    posterior_inclusion_probability = 'posterior_inclusion_probability_example' # str |  (optional)
    log2_fc = 'log2_fc_example' # str |  (optional)
    significant = 'significant_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_genes(gene_id=gene_id, hgnc_id=hgnc_id, gene_name=gene_name, synonym=synonym, region=region, neg_log10_pvalue=neg_log10_pvalue, effect_size=effect_size, posterior_inclusion_probability=posterior_inclusion_probability, log2_fc=log2_fc, significant=significant, biosample_term=biosample_term, biological_context=biological_context, label=label, method=method, files_fileset=files_fileset, source=source, name=name, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **gene_id** | **str**|  | [optional] 
 **hgnc_id** | **str**|  | [optional] 
 **gene_name** | **str**|  | [optional] 
 **synonym** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **effect_size** | **str**|  | [optional] 
 **posterior_inclusion_probability** | **str**|  | [optional] 
 **log2_fc** | **str**|  | [optional] 
 **significant** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenesFromVariants]**](GenesFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_genomic_elements**
> List[GenomicElementsFromVariants] variants_from_genomic_elements(region=region, region_type=region_type, biosample_term=biosample_term, biological_context=biological_context, method=method, files_fileset=files_fileset, page=page, limit=limit)

Retrieve variants associated with genomic elements.<br>   Example: region = chr1:976210-976314, <br>   region_type = accessible dna elements, <br>   biosample_term = EFO_0002067, <br>   biological_context = K562, <br>   method = caQTL. <br>   The limit parameter controls the page size and can not exceed 300. <br>   Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.genomic_elements_from_variants import GenomicElementsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str |  (optional)
    region_type = 'region_type_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_genomic_elements(region=region, region_type=region_type, biosample_term=biosample_term, biological_context=biological_context, method=method, files_fileset=files_fileset, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_genomic_elements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_genomic_elements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | [optional] 
 **region_type** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[GenomicElementsFromVariants]**](GenomicElementsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_phenotypes**
> List[VariantsFromPhenotypesItem] variants_from_phenotypes(phenotype_id=phenotype_id, phenotype_name=phenotype_name, neg_log10_pvalue=neg_log10_pvalue, method=method, label=label, var_class=var_class, files_fileset=files_fileset, source=source, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve variant-trait pairs from GWAS, SGE, cV2F, and CRISPR screens by phenotypes.<br>     The following parameters can be used to set thresholds on -log10 p_value: gt (>), gte (>=), lt (<), lte (<=). neg_log10_pvalue is only populated for GWAS records; it does not filter out SGE, cV2F, or CRISPR screen edges, which have no p-value field.<br>     Set verbose = true to retrieve full info on the studies.<br>     At least one of these fields is required: phenotype_id, phenotype_name, method, or files_fileset. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="gwas">GWAS</button> <button class="method-example-tab" data-method-example-tab="sge">SGE</button> <button class="method-example-tab" data-method-example-tab="cv2f">cV2F</button> <button class="method-example-tab" data-method-example-tab="crispr-screen">CRISPR screen</button> </div> <div class="method-example-panel is-active" data-method-example-panel="gwas"> <strong>GWAS:</strong> <div class="method-query-example"> <strong>Single result</strong>  <ul> <li>phenotype_id = EFO_0010325</li> <li>method = GWAS</li> </ul> </div> <div class="method-query-example"> <strong>Group results</strong>  <ul> <li>neg_log10_pvalue = gte:5</li> <li>method = GWAS</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="sge"> <strong>SGE:</strong> <div class="method-query-example"> <strong>Query by phenotype identifier</strong>  <ul> <li>phenotype_id = NCIT_C16407</li> <li>method = SGE</li> </ul> </div> <div class="method-query-example"> <strong>Query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI3125FMNW</li> <li>method = SGE</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="cv2f"> <strong>cV2F:</strong> <div class="method-query-example"> <strong>query by phenotype identifier</strong>  <ul> <li>phenotype_id = GO_0003674</li> <li>method = cV2F</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI3063JRLI</li> <li>method = cV2F</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="crispr-screen"> <strong>CRISPR screen:</strong> <div class="method-query-example"> <strong>Query by phenotype identifier</strong>  <ul> <li>phenotype_id = NTR_0001118</li> <li>method = CRISPR screen</li> </ul> </div> <div class="method-query-example"> <strong>Query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI2014OOZP</li> <li>method = CRISPR screen</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_from_phenotypes_item import VariantsFromPhenotypesItem
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    phenotype_id = 'phenotype_id_example' # str |  (optional)
    phenotype_name = 'phenotype_name_example' # str |  (optional)
    neg_log10_pvalue = 'neg_log10_pvalue_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    var_class = 'var_class_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_phenotypes(phenotype_id=phenotype_id, phenotype_name=phenotype_name, neg_log10_pvalue=neg_log10_pvalue, method=method, label=label, var_class=var_class, files_fileset=files_fileset, source=source, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_phenotypes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_phenotypes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phenotype_id** | **str**|  | [optional] 
 **phenotype_name** | **str**|  | [optional] 
 **neg_log10_pvalue** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **var_class** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[VariantsFromPhenotypesItem]**](VariantsFromPhenotypesItem.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_proteins**
> List[ProteinsFromVariants] variants_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, label=label, source=source, method=method, files_fileset=files_fileset, name=name, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve allele-specific transcription factor binding events from ADASTRA in cell type-specific context, <br>     allele-specific transcription factor binding events from GVATdb, pQTL from UKB by querying proteins, and predicted allele specific binding from SEMpl.<br>     Protein IDs support the following formats: ENSP00000384707.1 or ENSP00000384707 (Ensembl IDs) or P49711-2 (Uniprot ids).<br>     Set verbose = true to retrieve full info on the variant-transcription factor pairs, and the ontology terms of the cell types.<br>     At least one of these fields is required: protein_id, protein_name, uniprot_name, uniprot_full_name, dbxrefs, method, or files_fileset. <br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based. <br> <br>     <div class="method-examples"> <strong>Examples by method</strong> <p class="method-example-description">These examples are grouped by method; use the <code>method</code> filter to return data from a specific method.</p> <div class="method-example-tabs"> <button class="method-example-tab is-active" data-method-example-tab="adastra">ADASTRA</button> <button class="method-example-tab" data-method-example-tab="gvatdb">GVATdb</button> <button class="method-example-tab" data-method-example-tab="semvar">SEMVAR</button> <button class="method-example-tab" data-method-example-tab="pqtl">pQTL</button> </div> <div class="method-example-panel is-active" data-method-example-panel="adastra"> <strong>ADASTRA:</strong> <div class="method-query-example"> <strong>query by protein identifier</strong>  <ul> <li>protein_id = ENSP00000281043</li> <li>method = ADASTRA</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="gvatdb"> <strong>GVATdb:</strong> <div class="method-query-example"> <strong>query by protein identifier</strong>  <ul> <li>protein_id = ENSP00000315417</li> <li>method = GVATdb</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="semvar"> <strong>SEMVAR:</strong> <div class="method-query-example"> <strong>query by protein identifier</strong>  <ul> <li>protein_id = ENSP00000351458</li> <li>method = SEMVAR</li> </ul> </div> <div class="method-query-example"> <strong>query by files_fileset</strong> <p class="method-query-example-note">Each files_fileset maps to at most one method, so a <code>method</code> filter is usually not necessary.</p> <ul> <li>files_fileset = IGVFFI0005WRQP</li> <li>method = SEMVAR</li> </ul> </div> </div> <div class="method-example-panel" data-method-example-panel="pqtl"> <strong>pQTL:</strong> <div class="method-query-example"> <strong>query by protein identifier</strong>  <ul> <li>protein_id = ENSP00000263100</li> <li>method = pQTL</li> </ul> </div> </div> </div>

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.proteins_from_variants import ProteinsFromVariants
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    protein_id = 'protein_id_example' # str |  (optional)
    protein_name = 'protein_name_example' # str |  (optional)
    uniprot_name = 'uniprot_name_example' # str |  (optional)
    uniprot_full_name = 'uniprot_full_name_example' # str |  (optional)
    dbxrefs = 'dbxrefs_example' # str |  (optional)
    label = 'label_example' # str |  (optional)
    source = 'source_example' # str |  (optional)
    method = 'method_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    name = 'name_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_proteins(protein_id=protein_id, protein_name=protein_name, uniprot_name=uniprot_name, uniprot_full_name=uniprot_full_name, dbxrefs=dbxrefs, label=label, source=source, method=method, files_fileset=files_fileset, name=name, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_proteins:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_proteins: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protein_id** | **str**|  | [optional] 
 **protein_name** | **str**|  | [optional] 
 **uniprot_name** | **str**|  | [optional] 
 **uniprot_full_name** | **str**|  | [optional] 
 **dbxrefs** | **str**|  | [optional] 
 **label** | **str**|  | [optional] 
 **source** | **str**|  | [optional] 
 **method** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **name** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[ProteinsFromVariants]**](ProteinsFromVariants.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_variant_id**
> List[VariantsFromVariantID] variants_from_variant_id(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, r2=r2, d_prime=d_prime, ancestry=ancestry, organism=organism, verbose=verbose, page=page, limit=limit)

Retrieve genetic variants in linkage disequilibrium (LD).<br>    The following parameters can be used to set thresholds on r2 and d_prime: gt (>), gte (>=), lt (<), lte (<=).<br>     Set verbose = true to retrieve full info on the variants.<br>      At least one of these fields is required: variant_id, spdi, hgvs, rsid, ca_id, or region.<br>     Example: variant_id = NC_000011.10:9083634:A:T,<br>     spdi = NC_000011.10:9083634:A:T, <br>     hgvs = NC_000011.10:g.9083635A>T, <br>     rsid = rs60960132, <br>     ca_id = CA217534780, <br>     region = chr17:7166090-7166095 (maximum length: 10kb), <br>     r2 = gte:0.8, <br>     d_prime = gt:0.9, <br>     ancestry = EUR. <br>     The limit parameter controls the page size and can not exceed 500. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_from_variant_id import VariantsFromVariantID
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    rsid = 'rsid_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    region = 'region_example' # str |  (optional)
    r2 = 'r2_example' # str |  (optional)
    d_prime = 'd_prime_example' # str |  (optional)
    ancestry = 'ancestry_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    verbose = false # str |  (optional) (default to false)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_variant_id(spdi=spdi, hgvs=hgvs, rsid=rsid, ca_id=ca_id, variant_id=variant_id, region=region, r2=r2, d_prime=d_prime, ancestry=ancestry, organism=organism, verbose=verbose, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_variant_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_variant_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **rsid** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **region** | **str**|  | [optional] 
 **r2** | **str**|  | [optional] 
 **d_prime** | **str**|  | [optional] 
 **ancestry** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **verbose** | **str**|  | [optional] [default to false]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[VariantsFromVariantID]**](VariantsFromVariantID.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_from_variant_id_summary**
> List[VariantsFromVariantIDSummary] variants_from_variant_id_summary(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, page=page, limit=limit)

Retrieve a summary of genetic variants in linkage disequilibrium (LD).<br>     Example: variant_id = NC_000001.11:954257:G:C,<br>     hgvs = NC_000011.10:g.9090011A>G,<br>     spdi = NC_000011.10:9090010:A:G,<br>     ca_id = CA10655063<br>     The limit parameter controls the page size and can not exceed 100. <br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_from_variant_id_summary import VariantsFromVariantIDSummary
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_from_variant_id_summary(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_from_variant_id_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_from_variant_id_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[VariantsFromVariantIDSummary]**](VariantsFromVariantIDSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_genomic_elements_genes**
> List[VariantsGenomicElementsGenes] variants_genomic_elements_genes(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, nearby_genes=nearby_genes, organism=organism, page=page, limit=limit)

Retrieve genes whose expression is modulated by perturbing genomic elements that overlap a variant.<br>     The query starts from a variant, finds overlapping Perturb-seq genomic elements, then returns element-gene associations.<br>     By default (nearby_genes = true), only nearby genes on the same chromosome as the variant are returned, and the overlapping genomic element must be within 2 Mb of the gene TSS; distance_to_tss is included in the response.<br>     Set nearby_genes = false to return all genes linked to the overlapping elements regardless of chromosome or distance.<br>     At least one variant identifier is required: variant_id, spdi, hgvs, or ca_id.<br>     Example: variant_id = NC_000001.11:109426297:G:C,<br>     spdi = NC_000001.11:109426297:G:C,<br>     nearby_genes = true,<br>     files_fileset = IGVFFI0206LUDV,<br>     biological_context = HCASMC-hTERT,<br>     biosample_term = EFO_0022614.<br>     The limit parameter controls the page size and can not exceed 100.<br>     Pagination is 0-based.

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_genomic_elements_genes import VariantsGenomicElementsGenes
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    spdi = 'spdi_example' # str |  (optional)
    hgvs = 'hgvs_example' # str |  (optional)
    ca_id = 'ca_id_example' # str |  (optional)
    variant_id = 'variant_id_example' # str |  (optional)
    files_fileset = 'files_fileset_example' # str |  (optional)
    biosample_term = 'biosample_term_example' # str |  (optional)
    biological_context = 'biological_context_example' # str |  (optional)
    nearby_genes = true # str |  (optional) (default to true)
    organism = Homo sapiens # str |  (optional) (default to Homo sapiens)
    page = 0 # int |  (optional) (default to 0)
    limit = 56 # int |  (optional)

    try:
        api_response = await api_instance.variants_genomic_elements_genes(spdi=spdi, hgvs=hgvs, ca_id=ca_id, variant_id=variant_id, files_fileset=files_fileset, biosample_term=biosample_term, biological_context=biological_context, nearby_genes=nearby_genes, organism=organism, page=page, limit=limit)
        print("The response of AsyncIgvfCatalogApi->variants_genomic_elements_genes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_genomic_elements_genes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **spdi** | **str**|  | [optional] 
 **hgvs** | **str**|  | [optional] 
 **ca_id** | **str**|  | [optional] 
 **variant_id** | **str**|  | [optional] 
 **files_fileset** | **str**|  | [optional] 
 **biosample_term** | **str**|  | [optional] 
 **biological_context** | **str**|  | [optional] 
 **nearby_genes** | **str**|  | [optional] [default to true]
 **organism** | **str**|  | [optional] [default to Homo sapiens]
 **page** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] 

### Return type

[**List[VariantsGenomicElementsGenes]**](VariantsGenomicElementsGenes.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **variants_region_summary**
> VariantsRegionSummary variants_region_summary(region)

Retrieve a summary count of all methods reporting variants in a given region.<br>     Example: region = chr1:1157520-1158520 (maximum length: 10kb).

### Example


```python
import igvf_catalog_async_client
from igvf_catalog_async_client.models.variants_region_summary import VariantsRegionSummary
from igvf_catalog_async_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://catalog-api-dev.demo.igvf.org/api
# See configuration.py for a list of all supported configuration parameters.
configuration = igvf_catalog_async_client.Configuration(
    host = "https://catalog-api-dev.demo.igvf.org/api"
)


# Enter a context with an instance of the API client
async with igvf_catalog_async_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = igvf_catalog_async_client.AsyncIgvfCatalogApi(api_client)
    region = 'region_example' # str | 

    try:
        api_response = await api_instance.variants_region_summary(region)
        print("The response of AsyncIgvfCatalogApi->variants_region_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AsyncIgvfCatalogApi->variants_region_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**|  | 

### Return type

[**VariantsRegionSummary**](VariantsRegionSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful response |  -  |
**400** | Invalid input data |  -  |
**401** | Authorization not provided |  -  |
**403** | Insufficient access |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

