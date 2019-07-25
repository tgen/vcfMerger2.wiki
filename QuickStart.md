
# QuickStart

The core utility and main purpose of that tool is to MERGE VCFs information into one VCF without losing any data from the input vcfs
vcfMerger2 can merge from 2 to N VCFs files. 


###The simplest way for running vcfMerger2

The easiest way to use vcfMerger2 is: 
1. to call on the `vcfMerger2.py` script in `bin` directory (normally in your `PATH`; ( See [Installation](Installation) )
2. to use somatic [RAW VCFs](Glossary) from different variant caller as inputs

### Inputs are [RAW VCFs](Glossary)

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
quick details about the options used above:  
`-d` : Directory where the  temporary files will be written   
`-g` : Reference Genome in FASTA format  
`--toolnames` : piped ordered list of somatic variant caller toolnames; To see the list of tools compatible with vcfMerger2, click [here](Variant_Callers_Compatible)   
`--vcfs` : ordered piped list of [RAW VCFs](Glossary) from compatible somatic variant callers  
`--prep-outfilenames` : ordered piped list of Intermediate names for the vcfMerger2-prepped VCFs  
`--normal-sname` : Name of the Constitutional Sample as defined in at least one of the given Somatic RAW VCF      
`--tumor-sname` : Name of the Tumor Sample as defined in at least one of the given Somatic RAW VCF  
`-o` : Name of the Final Merged VCF  
***


### Help and Options
To get the full list of options of vcfMerger2, run: 

`python vcfMerger2.py --help`  
or  
`python3 vcfMerger2.py --help`

  
[top](#quickstart)