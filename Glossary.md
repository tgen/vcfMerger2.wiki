

# Glossary


Here some definitions of the vocabulary used


- `RAW VCF`:  VCF outputted by a variant caller; The VCFs has not be processed in any way

- `vcfMerger2-prepped VCF`: The `RAW` VCF has been processed to make the file compatible with vcfMerger2; As vcfMerger2 
requires the presence of specific Field and Flag in the `FORMAT` column, vcfMerger2 prepares, modifies, and updates VCF in the background;
This step is embedded into the core of vcfMerger2; 

- `vcfMerger2-prepped-ready VCF`: See `vcfMerger2-prepped VCF`  

- `vcfMerger2-ready VCF`: See `vcfMerger2-prepped VCF`

- `prepped vcf` : See `vcfMerger2-prepped VCF`

- `Prepare VCF`: Even though vcfMerger2 prepares vcfMerger2-prepped-ready VCFs in the background, vcfMerger2 provides a utility to prepare 
 manually and independently VCFs for merging; 


