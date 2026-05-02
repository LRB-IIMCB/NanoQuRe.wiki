To use NanoQuRe package, sequencing summary generated from Dorado is mandatory.


| Column name | Column description | Data type |
|---|---|---|
| `sample_id` | Name of the sample | character |
| `sequence_length_template` | Length of the read in base pairs | double |
| `template_duration` | Duration of the time spent by the molecule in a nanopore, excluding adapters and barcodes | double |
| `mean_qscore_template` | Mean Q-score, which is based on Phred quality score | double |
| `start_time` | Time elapsed since the beginning of sequencing | double |
| `channel` | From 1 to 512 in MinION | double |
| `mux` | 1-4 in every channel | double |
| `passes_filtering` | Quality criteria from producer | logical |