
# How to Install vcfMerger2
You can install vcfMerger2 in three ways:
1. download the git repository as a compressed archived, uncompressed and untar the archive, then optionally update your `PATH` with the command  
`export PATH=/install_directory/vcfMerger2/bin/:${PATH}` 

2. clone the repository and add the bin directory to your `PATH` as described above. 
3. clone a specific release version of vcfMerger2, such as for instance for the versio 0.5.0-beta, the following command:
`git clone git@github.com:tgen/vcfMerger2.git --release  0.6.1-beta` 
or
`git clone https://github.com/tgen/vcfMerger2.git --release  0.6.1-beta`


After installing, you may delete the test_data directory unless you want to run the demo script. 


# vcfMerger2 requirements

### Operating System Compatible
- linux system 
- not tested on MacOSx
- not windows-compatible

### Dependencies
 All the following tools **must** be in your `PATH` before running `vcfMerger2` scripts 
#### Shell
- grep
- awk
- echo
- find
- sed 

#### Python
- python 3.6.0 or up
 ##### Modules 
    - cyvcf2 (tested with versions: 0.8.2 or 0.8.4 ; other versions not tested and not recommended)
    - intervene
    - collections
    - argparse
    - getopt
    - gzip
    - json
    - logging
    - Pillow
    - natsort
    - shutil
    - subprocess
    - sys, os, time, re 
    - warnings
    
#### Other Tools
- samtools 1.7 or up
- bcftools 1.7 or up
- bedtools 2.26.0 or up
- vt v0.57721 or up (tests done with v0.57721)
- snpSift 4.3t or up (snpSift.jar)

