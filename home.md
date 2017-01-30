# Abundance Functions - The 50,000' view
A few general definitions
* **Gene Set**  any group of unique gene identifiers of the same type (eg, ENSG, ENSMUSG, Human Entrez, chicken Symbol) that associate by experimental outcome, function, cell type

  * **Experimental Gene Signature**  a GeneSet characteristic of an experimental system (eg, derived from statistical analysis of differential expression - treated vs. control)  *ExpGeneSig*

  * **Annotation Gene Signature**  a GeneSet derived from an Annotation Source  *AnnoGeneSig*
* **Annotation Source**  genomic data curated or systematically processed into a collection of gene sets (eg, KEGG, GO, msigdb, Fantom5). Note that each annotation source requires systematic processing to be compatible with Association Functions.
* **Background Gene Set**  list of all genes assayed in the Experiment
* **Association Functions**  set of tools developed at BCore to associate Experimental Gene Signatures with Annotation Sources

# Association Functions - The Extreme Close Up 
(ECU for the TLA fans!)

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
