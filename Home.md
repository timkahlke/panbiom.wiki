# **panbiom usage examples**

## Example 1: complete absence/presence core
Get a list of all OTUs that are present in all samples in the OTU table

`./panbiom BIOM_FILE OUTPUT_FILE`


## Example 2: complete core with threshold
Get a list of all OTUs that are present in all samples with at least 0.001 percentage of total abundance.
The actual threshold value will be calculated by 
_sum of all abundance values * GIVEN_THRESHOLD (in this case 0.001)_

`./panbiom -m 0.001 BIOM_FILE OUTPUT_FILE`



