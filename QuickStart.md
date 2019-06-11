
#QuickStart

The core utility and main purpose of that tool is to MERGE VCFs information into one VCF without losing any data from the input vcfs

### How to simply Merge VCFs

The easiest way to use vcfMerger2 is to call on the `vcfMerge2.py` script in `bin` directory (normally in your `PATH`)  
vcfMerger2 can merge from 2 to N vcfMerger2-upto-specs(#see section `What are "up-to vcfMerger2-specifications vcfs"?`) variants VCFs files. 

In most cases, you will have raw vcfs outputted by variant callers and run the command as shown in Example 1.
### CASE 1: Inputs are RAW VCFs
**Note:** What we mean by raw vcf is a vcf that a tool outputs, that is, a vcf that is not fully compatible for vcfMerger2. 
If the VCF comes one of our vcfMerger2-compatible variant caller, vcfMerger2 will take care of making the vcf ready for Merging.

###### Example_1  
``` 
vcfMerger2.py  
-d ${DIROUT}  
-g ${REF_GENOME_FASTA_FILE} 
--toolnames "strelka2|mutect2|lancet|octopus" 
--vcfs "./raw_tool_vcfs/strelka2.raw.vcf|./raw_tool_vcfs/mutect2.raw.vcf|./raw_tool_vcfs/lancet.raw.vcf|./raw_tool_vcfs/octopus.raw.vcf" 
--prep-outfilenames "strelka2.prepped.vcf|mutect2.prepped.vcf|lancet.prepped.vcf|octopus.prepped.vcf"
--normal-sname NORMAL_SAMPLENAME  
--tumor-sname TUMOR_SAMPLENAME 
-o merged.vcf 
```


### CASE 2: Inputs are vcfMerger2-Ready VCFs
**Note:** What we mean by vcfMerger2-Ready VCF is a vcf that has specific features (field or flag) in the FORMAT columns

###### Example_2
```
vcfMerger2.py    
-g ${REF_GENOME_FASTA_FILE}
-d ${DIROUT}  
--toolnames "strelka2|mutect2|lancet|octopus" 
--vcfs "strelka2.vcfMerger2-upto-specs-vcf.vcf|mutect2.vcfMerger2-upto-specs-vcf.vcf|lancet.vcfMerger2-upto-specs-vcf.vcf|octopus.vcfMerger2-upto-specs-vcf.vcf" 
--normal-sname NORMAL_SAMPLENAME  
--tumor-sname TUMOR_SAMPLENAME
-o merged.vcf
--skip-prep-vcfs
```

___
The most important feature in the Example_2 command above is the type of input vcf that *must* be used. 
"vcfMerger2-upto-specs-vcf" or "vcfMerger2-Ready" is the most important term here. This means all the inputs must be to specs before merging.
This implies:
* vcfs must already be to VCF specifications version v4.2 or later 
* vcf must contain the contigs information in the header (same list of contig in each vcf is best)
* vcfs must have the following fields/flags present in the FORMAT columns:
  * GT 
  * DP
  * AD
  * AR*


*AR is often called AF in some VCFs; you can then rename the flag, or add the AR flag manually based on the AF value or recalculate it from the AD flag
___


### Help and Options
To get the full list of options of vcfMerger2 tool, run: 

`python vcfMerger2.py --help`

