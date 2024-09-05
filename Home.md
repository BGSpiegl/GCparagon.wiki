# Welcome to the GCparagon wiki!

Created to keep track of known (unsolved) issues and warnings that the user can skip without any negative consequence.
Might get extended in the future.

Known issues:
- [ SOLVED since v0.6.9 ] broken default reference file paths after installation: when installing GCpargon with `pip install .`, the paths to the default files (as defined by `--reference-genome-build`) are broken. It is planned to provide a fix for this issue in an upcoming release. 

Warnings that can be ignored:
- multiple instances of "[W::hts_idx_load3] The index file is older than the data file: ..." popping up in stderr; because samtools complains if the index file (*.bai) is younger than the BAM file itself which could mean (but usually does not) that the index is outdated. This occurs if the BAM file and the index file were copied from one location to another. Usually, the much smaller index file is copied much faster than the BAM file which causes this date-related warning message