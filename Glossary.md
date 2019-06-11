

# Glossary


Here some definitions of the vocabulary used in the Wiki and README


- `RAW VCF`:  What we consider as `RAW VCF` is:
    1) a VCF outputted by a variant caller; The VCF has not be processed in any way
    2) or a VCF outputted by a variant caller that has been pre-filtered by PASS or pre-filtered in some other way **without** modifying, removing or adding fields of flags to the VCF

- `vcfMerger2-prepped VCF`: The `RAW` VCF has been processed to make the file compatible with vcfMerger2; As vcfMerger2 
requires the presence of specific Field and Flag in the `FORMAT` column, vcfMerger2 prepares, modifies, and updates VCF in the background;
This step is embedded into the core of vcfMerger2; 

- `vcfMerger2-prepped-ready VCF`: See `vcfMerger2-prepped VCF`  

- `vcfMerger2-ready VCF`: See `vcfMerger2-prepped VCF`

- `prepped vcf` : See `vcfMerger2-prepped VCF`

- `Prepare VCF`: Even though vcfMerger2 prepares vcfMerger2-prepped-ready VCFs in the background, vcfMerger2 provides a utility to prepare 
 manually and independently VCFs for merging; 

[top](#Glossary)
