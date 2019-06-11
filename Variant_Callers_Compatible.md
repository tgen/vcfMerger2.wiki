
# VCFs_Compatible_Variant_Callers

### Somatic Variant Callers
- lancet
- mutect2
- strelka2
- verdictjava

### Germline Variant Callers
- deepvariant
- freebayes
- haplotypecaller
- samtools
- strelka2


### How to make vcfMerger2-ready VCFs independently 

if vcfMerger2 accepts RAW vcfs directly as inputs, this is because, in the background, 
vcfMerger2 can modify internally the given raw vcfs and update them to vcfMerger2 specs before merging;  
To do so, vcfMerger2 Team developed scripts as utilities that can also be used independently of `vcfMerger2.py`.  
Scripts have been developed for the above listed variant callers.  
If the variant caller is not listed above, users can make their own `prep` script for their tool then create a pull-request on github, 
or open an issue with keyword `improvement` as first line in bloc text. 
    

### Scripts to Prepare VCFs
- To make  **somatic**  raw vcfs ready for vcfMerger2 merging step, the script `prep_vcf.sh` must be used  
- To make  **germline**  raw vcfs ready for vcfMerger2 merging step, use `prep_vcf_germline.sh`  

These scripts can be found in the folders `prep_vcfs` and `prep_vcfs_germline` respectively  

Usage Examples can be found in the [Examples](https://github.com/tgen/vcfMerger2/wiki/Examples#Examples) [Examples](Examples#Example_2) page;  
