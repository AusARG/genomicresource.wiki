## Genome assembly output

1. Sequences should be labelled to ensure uniqueness of identifiers to avoid confusions between different assembly runs or different species. Instead of `contig_1...n`, one can perhaps use [five letter abbreviation](https://www.uniprot.org/docs/speclist.txt) for species names, and assembly version number. For the human genome, it would be `>HUMAN_canuv1_Contig1`.
2. Sequences should be wrapped to 50-80 characters long. GenBank and RefSeq uses 70 character long strings for wrapping. This will allow for indexing using `samtools` and there were some other programs as well that has issues with super long strings for sequences.
3. Sequence headers may include `md5sum` of the sequence string in the description part to know if the file gets corrupted or if some else has modified bases in the sequences since the release.
4. If the genome is soft or hard masked for repeats, then creating versions of the assembly with `sm.fa`, `hm.fa` suffix may be useful.
5. Preferably, the order of the sequences in the assembly output should reflect the order of chromosomes if this information is known. If not, the convention is to have sequences ordered based on their size. This doesn't mean changing sequence IDs. Just the order in which they appear in the file.

## HiFi raw data trimming

See the VGP tutorial [here](https://training.galaxyproject.org/training-material//topics/assembly/tutorials/vgp_genome_assembly/tutorial.html#get-data) for details.

```
                    AACGGAGGAGGAGGA             PCR primer from PacBio Run XML
....................===============             matches
AAAAAAAAAAAAAAAAAATTAACGGAGGAGGAGGA             UniVec gnl|uv|NGB00973.1:1-35 Pacific Biosciences C2 Primer
  ATCTCTCTCAACAACAACAACGGAGGAGGAGGAAAAGAGAGAGAT PacBio Run XML Left Adapter, VGP first adapter
  ATCTCTCTCTTTTCCTCCTCCTCCGTTGTTGTTGTTGAGAGAGAT Univec gnl|uv|NGB00972.1:1-45 Pacific Biosciences Blunt Adapter, VGP second adapter
  =========.....=..=..=...=..=..=.....========= matches

1. `TAGAGAGAGAAAAGGAGGAGGAGGCAACAACAACAACTCTCTCTA` is labelled as the Right Adapter in PacBio Run XML. This is reverse (not reverse complement) of the PacBio Left Adapter.
2. `AAGCAGTGGTATCAACGCAGAGTACT`  primer adapter from https://www.pacb.com/wp-content/uploads/Application-Note-Considerations-for-Using-the-Low-and-Ultra-Low-DNA-Input-Workflows-for-Whole-Genome-Sequencing.pdf
```

UniVec screening of assembly for vector contamination.

1. [About VecScreen](https://www.ncbi.nlm.nih.gov/tools/vecscreen/about/)
2. [Interpretation of results](https://www.ncbi.nlm.nih.gov/tools/vecscreen/interpretation/)
3. [Contamination](https://www.ncbi.nlm.nih.gov/tools/vecscreen/contam/)
4. [UniVec Database](https://www.ncbi.nlm.nih.gov/tools/vecscreen/univec/)
5. [UniVec Stats](https://www.ncbi.nlm.nih.gov/tools/vecscreen/uvcurrent/#Statistics)
6. [UniVec Contents](https://www.ncbi.nlm.nih.gov/tools/vecscreen/uvcurrent/#Replist)

UniVec Vector searching using BLASTN

```
blastn -db pbadapters/UniVecDB -query input file.fasta -task blastn \
-reward 1 -penalty -5 -gapopen 3 -gapextend 3 -dust yes -soft_masking true -evalue 700 -searchsp 1750000000000 \
-outfmt "6 qseqid sseqid length score qstart qend qlen pident"
```