
# Extra_Features

Note: This section is for Advanced Users
# vcfMerger2 Additional Features

The Core of vcfMerger2 is to merge 2 to N vcfs into one vcf without losing any data from all the vcfs.
If this feature was the main driver for creating this tool, additional features have been implemented.
- making venn diagrams
- filtering raw vcfs by PASS only when raw vcfs are the inputs.
- filtering prepped vcfs before merging if variant-caller-specific filtering is needed before merging

Here a complete vcfMerger2 flowchart summary of the steps from raw vcfs to merged vcfs with filtering-prepped-filtering stages 

## vcfMerger2's Additional Features
###### for known variant caller, we provide scripts allowing preparing the tool-specific vcf to specifications for the merger tool
###### We provide a prep_vcf.sh script that allows to prep vcf independently from the main executable that is vcfMerger2.py located in the bin directory
###### Furthermore, we also provide a simplified way of filtering input vcf by PASS and to filter prepped vcfs the same way you would using snpSift directly. 
![flowchart](https://github.com/tgen/vcfMerger2/blob/master/images/vcfMerger2.flowchart.png)
 

Examples of different cases are available in the [Examples](https://github.com/tgen/vcfMerger2/wiki#Examples) section of the Wiki pages