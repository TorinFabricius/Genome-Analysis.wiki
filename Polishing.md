## Polishing

The assembly was polished using Pilon by mapping trimmed Illumina reads to the Flye assembly.

The polished assembly was then evaluated again using QUAST and BUSCO to assess improvements in assembly quality.

The QUAST analysis after polishing showed only minor changes in assembly statistics. The total length increased slightly from 9.62 Mb to 9.64 Mb, and the N50 increased from 5.05 Mb to 5.06 Mb. The number of contigs remained unchanged at 15, indicating that polishing did not affect the overall assembly structure.

The BUSCO analysis showed a small improvement in completeness, from 5.6% to 5.8%. This suggests that polishing corrected some base-level errors and slightly improved gene recovery.

Overall, polishing improved sequence accuracy but did not significantly change assembly contiguity, which is expected for this type of analysis.

| Metric | Before polishing | After polishing |
|----------|----------:|----------:|
| Number of contigs | 15 | 15 |
| Largest contig (bp) | 5,054,216 | 5,065,236 |
| Total length (bp) | 9,623,218 | 9,643,012 |
| N50 (bp) | 5,054,216 | 5,065,236 |
| L50 | 1 | 1 |
| GC (%) | 41.72 | 41.56 |