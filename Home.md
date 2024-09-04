# Welcome to the GCparagon wiki!

Created to keep track of known (unsolved) issues and warnings that the user can skip without any negative consequence.
Might get extended in the future.

Known issues:
- broken default reference file paths after installation: when installing Gcpargon with `pip install .`, the paths to the default files (as defined by `--reference-genome-build`) are broken. It is planned to provide a fix for this issue in an upcoming release. 

Warnings that can be ignored:
- multiple instances of "[W::hts_idx_load3] The index file is older than the data file: ..." popping up in stderr; because samtools complains if the index file (*.bai) is younger than the BAM file itself which could mean (but usually does not) that the index is outdated. This occurs if the BAM file and the index file were copied from one location to another. Usually, the much smaller index file is copied much faster than the BAM file which causes this date-related warning message
- multiple instances of ```/src/GCparagon/utilities/plot_distributions.py:515: RuntimeWarning: Precision loss occurred in moment calculation due to catastrophic cancellation. This occurs when the data are nearly identical. Results may be unreliable.``` which is usually preceded by a GCparagon info output `Could not achieve a reduction of reconstruction error`; this occurs during computing the skew and the kurtosis of the genomic interval weights for visualization in the initial optimization phase and only affects the `<SAMPLE_NAME>.preselectedRegionWeights_refGCreconstruction.png` plot. The reason for this to happen might be that the FGCD (fragment GC content distribution) was already quite close to the reference GC content and applying a naive interval-wise optimization is not improving that.