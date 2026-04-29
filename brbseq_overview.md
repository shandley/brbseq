# BRB-seq (Bulk RNA Barcoding and sequencing)

A cost-effective, high-throughput method for gene expression profiling. Developed by the Deplancke lab (EPFL) — published in Genome Biology (2019). Bridges the gap between expensive standard RNA-seq and single-cell approaches.

## How it works

1. RNA from multiple samples is reverse-transcribed using barcoded oligo-dT primers (each sample gets a unique barcode)
2. Barcoded cDNAs are pooled early — before library prep
3. A single library is prepared from the pool (tagmentation-based, like Tn5)
4. Sequenced and demultiplexed computationally

## Key advantages

- **Cost**: ~10-20x cheaper per sample than standard RNA-seq, since library prep is done once on the pool
- **Throughput**: Can process 96+ samples in a single library
- **Low input**: Works with relatively small amounts of RNA
- **Simplicity**: Fewer hands-on steps than traditional protocols

## Limitations

- 3'-biased — you get gene-level counts, not full-length transcript info (no isoform/splicing analysis)
- Not ideal for detecting novel transcripts or structural variants
- Quantification is UMI-based, similar to single-cell workflows

## Bioinformatics

- The lab provides **BRB-seqTools** for demultiplexing and alignment
- Downstream analysis is similar to standard count-based differential expression (DESeq2, edgeR, etc.)
