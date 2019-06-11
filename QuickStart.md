
#QuickStart

The core utility and main purpose of that tool is to MERGE VCFs information into one VCF without losing any data from the input vcfs

### Help and Options
To get the full list of options of vcfMerger2 tool, run: 

`python vcfMerger2.py --help`


### The Simplest way to run vcfMerger2

The easiest way to use vcfMerger2 is to call on the `vcfMerger2.py` script in `bin` directory (normally in your `PATH`; See [Installation](Installation)  
vcfMerger2 can merge from 2 to N VCFs files. 

In most cases, you will have raw vcfs outputted by variant callers and run the command as shown in Example 1.  

### CASE 1: Inputs are [RAW VCFs](Glossary)

###### Example_1  
``` 
vcfMerger2.py  
-d ${DIROUT}  
-g ${REF_GENOME_FASTA_FILE} 
--toolnames "strelka2|mutect2|lancet" 
--vcfs "strelka2.raw.vcf|mutect2.raw.vcf|lancet.raw.vcf" 
--prep-outfilenames "strelka2.prepped.vcf|mutect2.prepped.vcf|lancet.prepped.vcf"
--normal-sname NORMAL_SAMPLENAME  
--tumor-sname TUMOR_SAMPLENAME 
-o merged.vcf 
```

***
  
