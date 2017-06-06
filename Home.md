# **panbiom usage examples**

## Example 1: complete absence/presence core
An OTU is considered a core OTU if
* it is present in all samples/treatments in the biom file

`./panbiom.py BIOM_FILE OUTPUT_FILE`

***


## Example 2: complete core with threshold
An OTU is considered a core OTU if
* it is present in all samples/treatments in the biom file
* the abundance in all samples/treatments is equal or higher than the given threshold

The actual threshold value will be calculated by 
_sum of all abundance values * GIVEN_THRESHOLD_

`./panbiom.py -m GIVEN_THRESHOLD BIOM_FILE OUTPUT_FILE`

***
## Example 3: Treatment core OTUs based on the treatment abundance threshold
An OTU is considered a core OTU if
* it is present in all samples/treatments given in the treatment file
* the abundance in all given samples/treatments is above the given threshold **wrt the sum of the abundances of the given treatments**

`./panbiom.py -m GIVEN_THRESHOLD -t TREATMENT_FILE BIOM_FILE OUTPUT_FILE`

Here, the TREATMENT_FILE is a text file of sample/treatment names that should be considered for the analysis, i.e., a sub-set of the sample/treatment names in the biom file, with one line per sample/treatment name.

***

## Example 4: Treatment core OTUs based on overall threshold
An OTU is considered a core OTU if
* it is present in all samples/treatments given in the treatment file
* the abundance in all specified samples/treatments is above the given threshold **wrt the sum of the abundances of the complete data set**

`./panbiom.py -m GIVEN_THRESHOLD -t TREATMENT_FILE -p c BIOM_FILE OUTPUT_FILE`

Here, the TREATMENT_FILE is a text file of sample/treatment names that should be considered for the analysis, i.e., a sub-set of the sample/treatment names in the biom file, with one line per sample/treatment name.

**Note**
In this case the actual threshold value is calculated based on the complete data set not just on the sum of the sub-set.


***

## Example 5: Core of given replicate threshold
An OTU is considered a core OTU if
* the OTU abundance is equal or bigger the given threshold in at least given number of replicates per treatment

`./panbiom.py -m GIVEN_THRESHOLD -t TREATMENT_FILE -r NUMBER_OF_REPLICATES BIOM_FILE OUTPUT_FILE`

Here the TREATMENT_FILE has two columns per line:
1. sample/treatment name
2. group name

Samples/treatments are grouped by the group name and the abundance threshold must be met by at least NUMBER_OF_REPLICATES members of each group to be considered a core OTU.