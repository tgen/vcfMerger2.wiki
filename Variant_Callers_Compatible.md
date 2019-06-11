
# VCFs_Compatible_Variant_Callers

### Somatic Variant Callers

- lancet (1.0.7)
- mutect2 ()
- strelka2 (2.9.10)
- verdictjava (1.6.0)

### Germline Variant Callers [feature under development]
- deepvariant
- freebayes
- haplotypecaller
- samtools
- strelka2  

<br/><br/> 
**Note:**  The value in parenthesis is the version of the tool from which we got the [RAW VCF](Glossary) that was used for developing vcfMerger2 ; 
newer versions of these tools should work as long as their outputted VCFs have the SAME fields and/or flag required for vcfMerger2 ; 
New fields or flags will not impact vcfMerger2  

***
### What to do if your variant caller is not listed?
If your variant caller is not listed above, you can make their own `prep` script for your tool and then create a pull-request on github to ask vcfMErger2 Team to add it,
 or open an issue with keyword `improvement` as first line in bloc text and provide a full RAW VCF from your tool. 
 