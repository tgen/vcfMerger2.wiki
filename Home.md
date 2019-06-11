
<p align="center">
<img src="https://github.com/tgen/vcfMerger2/blob/master/images/vcfMerger2.logo.png"/>
</p>

***

# What is vcfMerger2?
**vcfMerger2 is a tool for merging from 2 to N vcfMerger2-specs vcf files**. 

## How vcfMerger2 operates?
vcfMerger2 takes either raw or vcfMerger2-ready vcfs from different variant callers and merge them losslessly.
This merging process is the CORE of vcfMerger2 tool.

## vcfMerger2 Core Tool
![flowchart](https://github.com/tgen/vcfMerger2/blob/master/images/vcfMerger2_Flowchart_Core_Functionality.rawVCF.png)
###### This is the **CORE** functionnality of the vcfMerger2 tool: Merging N vcfs.
###### [Example_1](https://github.com/tgen/vcfMerger2/wiki#Examples#Example_1) and [Example 2](https://github.com/tgen/vcfMerger2/wiki#Examples#Example_2) in [QuickStart](https://github.com/tgen/vcfMerger2/wiki#QuickStart) section show you the *two main cases* you will encounter
 


## vcfMerger2 Utilities and Additional Features

Before merging the vcfs' data, each vcf file MUST be brought up to vcfMerger2 specifications. 
These specs follow vcf specifications but has one specific requirement.
The `FORMAT` fields must contain expected flags.

vcfMerger2 team has provided scripts to bring vcfs up to vcfMerger2 specs. 
So far, there are only few supported variant caller tools. See [Variant_Callers_Compatible](https://github.com/tgen/vcfMerger2/wiki#VCFs_Compatible_Variant_Callers) wiki page    

Beside the preparation of vcfs, vcfMerger2 tool provides: 
- a way of creating venn diagrams or upset plots
- options to filter vcfs [advanced users]


### License
vcfMerger2 is under MIT licence.

