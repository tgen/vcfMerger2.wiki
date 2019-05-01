
<p align="center">
<img src="https://github.com/tgen/vcfMerger2/blob/master/vcfMerger2.logo.png"/>
</p>

# What is vcfMerger2?
vcfMerger2 is a tool for merging from 2 to N vcf files. 

It can be a group of somatic vcfs or a group of 

This tool allows merging from 2 to N somatic vcfs obtained after running different variant callers using the same bam file(s). 
**vcfMerger2** will generates one vcf.

#### How vcfMerger2 operates?
vcfMerger2 inputs are raw vcfs outputted from variant callers.

Before merging the vcfs' data, each vcf file MUST be brought up to vcfMerger2 specifications. These specs follow vcf specifications but has one specific requirement.
The `FORMAT` fields must contains expected flags.

vcfMerger2 team has provided scripts to bring vcfs up to vcfMerger2 specs. So far, there are only few supported variant caller tools (see section: **_what vcfs and tools are supported?_** below)   

vcfMerger2-upto-spces vcfs are merged. The merging is lossless by default (bigger vcfs). Lossless means the merged vcf 
will contain ALL the information from **ALL** the inputs vcfs


# How to Install 
You can install vcfMerger2 in three ways:
1. download the git repository as a compressed archived, uncompressed and untar the archive, then optionally update your `PATH` with the command  
`export PATH=/install_directory/vcfMerger2/bin/:${PATH}` 

2. clone the repository and add the bin directory to your `PATH` as described above. 
3. clone a specific release version of vcfMerger2, such as for instance for the versio 0.5.0-beta, the following command:
`git clone git@github.com:tgen/vcfMerger2.git --release  0.6.1-beta` 
or
`git clone https://github.com/tgen/vcfMerger2.git --release  0.6.1-beta`


After installing, you may delete the test_data directory unless you want to run the demo script. 

