# ETL - Array Functions
This needs to be filled in by someone using the functions. Below is a proposed format. <br>
Suggest that this page have a high-level flow chart, and a function-by-function *description* that can help a user select a function, then link to a detailed page for each function.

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
