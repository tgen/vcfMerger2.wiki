
# Compatible_Variant_Callers

### Somatic Variant Callers

- lancet ([1.0.7](https://github.com/nygenome/lancet/releases))
- mutect2 ([4.0.8.1](https://software.broadinstitute.org/gatk/download/))
- strelka2 ([2.9.10](https://github.com/Illumina/strelka/releases))
- vardictjava ([1.6.0](https://github.com/AstraZeneca-NGS/VarDictJava/releases))

### Germline Variant Callers [feature under development]
- deepvariant ([0.8.0](https://github.com/google/deepvariant/releases))
- freebayes ([1.2](https://github.com/ekg/freebayes/releases))
- haplotypecaller ([4.0.8.1](https://software.broadinstitute.org/gatk/download/))
- samtools ([1.9](http://www.htslib.org/download/))
- strelka2 ([2.9.10](https://github.com/Illumina/strelka/releases)) 

<br/><br/> 
**Note:**  The value in parenthesis is the version of the tool from which we got the [RAW VCF](Glossary) that was used for developing vcfMerger2 ; 
newer versions of these tools should work as long as their outputted VCFs have the SAME fields and/or flag required for vcfMerger2 ; 
New fields or flags will not impact vcfMerger2  

***
### What to do if your variant caller is not listed?
If your variant caller is not listed above, you can make their own `prep` script for your tool and then create a pull-request on github to ask vcfMErger2 Team to add it,
 or open an issue with keyword `improvement` as first line in bloc text and provide a full [RAW VCF](Glossary) from your tool.  
 
 
 
 [top](./#Compatible_Variant_Callers)