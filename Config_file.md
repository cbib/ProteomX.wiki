# Config files

The config file allow the user to define custom parameters for each step (that is, snakemake rule) of the pipeline. 
It is useful to understand how Snakemake pipelines are organized to understand the structure of this config file.
Config files are provided in the test data. 

Format of the configuration file : JSON.


## Rules

##### all
This section regroup parameters used in more than one rule.
* **`metadata_col`** (list of str): columns to keep in the dataframe throughout the analysis. These columns do not 
contain abundance data. Default value: `['Accession', 'Description']`
* **`values_cols_prefix`** (str): prefix for all abundance columns names. Used to filter all columns with abundance values by regex. Default value : `VAL`.
* **`id_col`** (str): column name of the compound identifiers. Default value: `Accession`.
* **`divide`** (logical): boolean value to indicate if the initial data frame is divided in the course of the pipeline. 
Set to `false` if there is only one comparison possible between groups of samples in the data. Otherwise, use`true` (when the 
initial file is divided in several files to analyse each comparison independently from the others.) Default value: `false`.
* **`reference`** (str): name of the group to use as reference. Can be a specific group (ex: `patients`) or the suffix 
added (ex: `reference`). The reference group is used as denominator in the ratio computation, and in `overlap` if method is asymmetric. 
* **`specific_proteins`**: category of proteins found in only one group of sample, evaluated in the `missing_values` step. 	
    * **`keep`** (logical): `true` if the proteins found only in one condition are to be kept, `false` otherwise. Default value: `true`.
	* **`column_name`** (str): specify the name of the column used to to save information on proteins that are present 
	in both conditions (`both`) or only one (`specific`). Default value: `specific_proteins`

##### convert_to_csv
First step : convert the initial excel file with proteomics data to csv file, and check for errors.
* **`worksheet`** (int or str): name of the excel sheet with data to analyse. Default value: `O`.
* **`values_to_replace`**  (dict): look up dictionary to use for replacement of values in the dataframe. Use json null if 
none to replace. Default value: `null`.
* **`index_col`** (int, str, sequence of int / str, or False): column to use as index. [Pandas option](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html).
 Default value: `null`.
* **`rows_to_skip`** (list-like, int or callable, optional): number of rows to skip. [Pandas option](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html)
 Default value: `null`.
	
##### mapping
Second step: label the abundance columns in the initial file with either user sample names or automatically generated 
sample names (created from available metadata). An additional file is necessary for this step, which link each sample in
 the proteomics data file to metadata such as the group to which it belongs (example of groups: "patient" vs. "control", 
 "treated" vs. "untreated") or other values (age, clinical features...). For more detailed information, see [[Link Text|Mapping]].
  
* **`col_label`** (str): name of the column in the mapping file where column name of the raw data file are. Default value: `original label`.
* **`user_names`** (logical): determine if ProteomX create custom identifiers for each sample based on the provided 
metadata or use sample names defined by the user.
* **`col_for_mapping`** (list of str): ordered list of the columns to use in order to rename samples data column. No default values.
	
##### preprocessing: Filter the data based on proteomics criteria
Filters can be applied by discarding certain values (to_discard), by keeping some values (to_keep) or only one value (unique). 
Set `column_id` to json null if there is no column or  no filters to apply.

* **`unique_peptides`**: Proteins are inferred from the presence of a set of peptides. Some peptides are found in only 
one protein : they are described as `unique peptides` of the protein. To ensure the robustness of the result, it is 
recommended to keep proteins that are defined by at least 2 unique peptides.
    * **`column_id`** (str): name of the column to use for subsetting data. Proteome Discoverer : `# Unique peptides`
	* **`to_discard`**: list of values (str or int) to DISCARD. Remove rows where these values are found in the appropriate column (defined with the column_id). Typical values : 0 and 1

* **`contaminant`**: Is the protein detected as a contaminant ? It can be human contaminant such as keratin (hair), or bovine (from culture medium), etc. 
    * **`column_id`** (str): name of the column to use for subsetting data. Default value (Proteome Discoverer): `Contaminant`	
	* **`to_discard`**: list of values (str or int) to DISCARD. Remove rows where these values are found in the appropriate column `column_id`. Default values : `[1, "1", true, "True"]`
	
* **`master_protein`**: Proteins are inferred from the peptides found. Some sets of peptides can define one or more 
proteins, and it is impossible to determine which one was in the experiment mixture. The proteins inferred from a certain set of 
peptides represent a protein group. Only one protein in the group is considered as the `master protein` and is used for 
 data analysis. For more detailed information, see [[Link Text|Mapping]]
    * **`column_id`**: (str): name of the column where the nature of protein are saved. Default value (Proteome Discoverer): `Master`.
    * **`unique`**: (str): keep rows  Default value (Proteome Discoverer): `Master Protein`.
		  
		  
##### reduction: 
In order to compare proteins and use a reasonable range of values, values are reduced, that is, divided by the standard deviation.
* **`on`** (`line` or list of str as used in the mapping file). Default value: `line`. 
* **`ddof`** (int): stands for "Delta Degrees of Freedom". used in the computation of standard deviation. Numpy option: The divisor used in calculations is N - ddof, where N represents the number of non-NaN elements. By default ddof is zero.


##### missing_values
This step remove the proteins with too much missing values for specified groups. Specific proteins are evaluated at this step. 
* **`on`** (list of str): columns in the mapping_file to use. Determine groups of samples. No default values. 
* **`max_na_percent_proteins`** (int): max tolerated percentage of NaN in the considered group of sample per protein. Default value: `34`
* **`max_na_percent_samples`** (int): max tolerated percentage of NaN for each sample. Default value: `80`.
* **`output_json`** (str): name of the json output saving the percentage of NaN per sample. 

##### CV
The coefficient of variation (CV) is defined as the mean divided by the standard deviation of a set of values. This metric is
used to evaluate the dispersions of values. For each protein, the CV is computed on the specified group. 
* **`on`** (list of str): columns in the mapping_file to use. Determine groups of samples. No default values
* **`threshold`** (int): maximum authorized value for CV. Default: `0.5`.

##### log2fc
For each protein, compute the ratio & log2FC between the two compared groups.
* **`method`** (str). Available methods: `arithmetic` mean or `geometric` mean. Default: `geometric`. 

##### overlap
For each protein, compute the difference between value intervals. For a more detailed explanation, see [[Link Text|WikiPage]].
* **`method`** (str). Available methods: `symmetric` or `asymmetric`. Default value: `symmetric`.

##### ttest
Statistical analysis step. Only two methods are available at the moment: Student t-test and Welch t-test. 
* **`equal_var`** (logical): if this parameter is set to `true`, it means that variances from both populations are equal, hence computing
 Student t-test. On the contrary, if set to `false`, computes Welch t-test. Default value: `false`.
* **`correction_method`** (str): multiple testing correction method used to add a column with corrected p-values (or 
adjusted p-values: `padj` in the data frame). Available methods: Benjamini Hochberg (`fdr_i`). Default value: Benjamini Hochberg (`fdr_i`).
* **`sort_result_by`** (str): column to use to sort values when exporting result. Default value: `padj`.

##### gene_name 
Add two columns to the data frame : one with gene symbol retrieved from accession number, the second one with the UniProt bank (Swiss-Prot or TReMBL). 
Remove proteins associated with the same gene symbol. 
* **`organism`** (str). Available organisms: `hsapiens` or `mmusculus`. Default value: hsapiens.
* **`gene_name_source`**: str. `gProfiler` or `annotation_files` from UniProt (Swiss_prot & TReMBL). Default: `annotation_files`
* **`accession_source`** (str): name of the column to use. Default: `Accession`
* **`fragment`** (logical): "fragment" proteins are proteins without canonical sequences. Information available with the 
description provided by UniProt. Default value: `true`
* **`no name**` (logical): if `true`, remove proteins that don't have any associated gene symbol. Default value: `true`.
