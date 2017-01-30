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

# Abundance Functions - by category 
### Extract, Transform, Load (ETL) Functions
These functions are very assay specific, but are likely to have elements that are reusable within an assay type, and even across assay types. These are functions that are used to read in data in particular data formats, potentially merge into a single RawExperimentalData table.

### [ETL - Array Data](Etl array)<br>
Currently supported array types... etc.



### [gs.pval()](gs.pval)
Associates an Experimental Gene Signature with Annotation Gene Signatures from a single Annotation Source by hypergeometric test. Returns p-Value and FDR corrected E-value.

**Note**  This is usually called from ags.wrapper (see below)

##### Package details for reporting methods
Language:  R<br>
Required Package:  stats <br>
Function:  phyper() <br>
Version number (packageVersion("stats")) is automatically reported in the ags.wrapper() return.


### [ags.wrapper()](ags.wrapper)
Wrapper for gs.pval() that 
* Imports Annotation Gene Signatures (*ags*)
* Compares one or more Experimental Gene Signatures (*egs*) against the *ags*
* Creates an output CSV of the association results
  * Creates an output CSV of the settings that can be used for reference reporting and to replicate the reported results
* Returns
  *  list of data.tables consisting of gene signature results by annotation source
  *  list of matrices with the occurrence matrix for each annotation source. Rows are gene names, columns are pathway names
  *  list of settings used to calculate the association by annotation source

*

##### Package details for reporting methods
Language:  R<br>
Required Package:  stats <br>
Function:  phyper() <br>
Version number (packageVersion("stats")) is automatically reported in the ags.wrapper() return.
