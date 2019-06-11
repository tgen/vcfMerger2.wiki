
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
###### This is the **CORE** functionnality of the vcfMerger2 tool
###### when user already has vcfMerger2-merge-ready VCFs, running vcfMerger2 executable is as easy as pie
###### The example [Example_1](#Examples/Example_1) and [Example 2](#Examples/Example_2) in QuickStart section show you the two main cases you will encounter
 

## What are "up-to vcfMerger2-specifications vcfs" a.k.a vcfMerger2-ready vcfs?
In order to merge the vcf from different tools, common information within the `FORMAT` field is required. Here we have 
decided to have the following four flags present in the FORMAT columns of the merged vcf, `GT`,`DP`,`AR` and `AD`. 
These four fields are fields defined in the VCF specifications and are often the fields used for filtering variants.

In order to get these four fields in the merged vcf, these fields MUST be present in the input vcfs. Unfortunately, not all 
of these fields are present in the `FORMAT` columns of the vcfs outputted by variant callers. 
 
To add these fields to the vcfs before merging them, **we provide** scripts 
that bring up to vcfMerger2 specifications teh vcfs from some variant callers. [ see Utilities section ] 



## vcfMerger2 Utilities
Before merging the vcfs' data, each vcf file MUST be brought up to vcfMerger2 specifications. These specs follow vcf specifications but has one specific requirement.
The `FORMAT` fields must contain expected flags.

vcfMerger2 team has provided scripts to bring vcfs up to vcfMerger2 specs. So far, there are only few supported variant caller tools (see section: **_what vcfs and tools are supported?_** below)   

vcfMerger2-upto-spces vcfs are merged. The merging is lossless by default (bigger vcfs). Lossless means the merged vcf 
will contain ALL the information from **ALL** the inputs vcfs

