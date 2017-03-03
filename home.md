

![Abundance](/uploads/706df936fc32c74fa1328530c4fb7290/Abundance.png)![AbundanceFunctions.overview.2017.02.03](/uploads/52217b64c87c87335f56af973cb0cb42/AbundanceFunctions.overview.2017.02.03.tiff)

# Abundance Functions - The 50,000' view
These are a set of common functions support analysis of abundance data sets - array, sequencing, proteomics. Each experiment and data type will require a custom main routine, and an interative analytic process.
<br>
**NOTE**:  The data names are not hard coded, so these are meant to be descriptive only. However, we may want to consider a code sweep in which we unify how we refer to different data types to minimized confusion. Try to include name associations in further documentation.
<br>
Important Data Types
* **MetaData**  Data about your data. I tend to implement this as a data.table, with each row representing a single assay. This can include: file name associations, experimental variables (treatment, diagnosis, sex, age, dose, technical replicate #, etc), potential confounding factors (eg, batch effects), grouping variables. 
  * **ExptID** A unique identifier for each assay. This will be carried through the entire analysis
  * **Independent Variable(s)** A column for each potential grouping variable.
* **RawExperimentalData** This data.table should represent ALL of the values that were measured in the assay, whether they were detected or not. This information will be used to generate the background data set for enrichment/pathway analysis using the AssociationFunctions.
  * **AssayID** This corresponds to the assay specific probe identifier.
  * **UniqueID** A unique identifier for each row if the AssayID values are not unique
  * **AssayData** One column of data per assay.
  * **AssayFlags** May or may not apply - assay specific flags indicating data quality
* **ExperimentalData** data.table / matrix of filtered data for analysis; subset of RawExperimentalData. At a minimum, contains:
  * **UniqueID** A unique identifier column (data.table) or row name (matrix) 
  * **AssayData** One column of data per assay.

## Additional Required Repositories
* **IGLTools** tools specific to array processing with IGL collaborations
* **TCRSeqTools** tools specific to TCRSeq
* **affyArrayProcessing** not sure how this is separate from IGLTools...
* **bcorePlotting** useful tools for creating BCore standard format plots
* **GenomicsFunctions** useful tools for mapping to genomes
* **AlignmentFunctions** not sure how this is separate from GenomicsFunctions
* **AssociationFunctions** functions for calculating gene enrichment/pathway associations
* **UtilityFunctions** tools with no other apparent home....

# Abundance Functions - by category 
## Extract, Transform, Load (ETL) Functions
These functions are very assay specific, but are likely to have elements that are reusable within an assay type, and even across assay types. These are functions that are used to read in data in particular data formats, potentially merge into a single RawExperimentalData table.

## [ETL - Array Data](Etl array)<br>
Currently supported array types... etc.

Need to add:  ETL - Proteomics, ETL - Sequencing, others? Finer?

<br>
## Bias Reduction Methods
These functions apply bias reduction to experimental data. Depending on the nature of the assay, bias reduction may be applied to a matrix of all data, or to subsets of data.<br><br>
#### *Currently supported methods*
* **background addition**
* **loess**
* **quant**
* **qspln**
* **lowess**

Need to add:  Link to a wiki with function details.

<br>
## Summarize
Set of functions to summarize array data. I am not familiar with these functions, and haven't documented them at all. <br>
May be reasonable to generalize them for summarizing proteomics data...
<br>

Need to add:  Link to a wiki with function details.


<br>
## Differential Analysis
Functions used to analyze the data.<br><br>

#### *Currently supported models*
* **TBD...**

Need to add:  Link to a wiki with function details.
