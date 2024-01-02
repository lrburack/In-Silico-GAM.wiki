<p>
Homolog maps provide an easy way to simulate homologous loci that are experimentally indistinguishable, and support any level of ploidy. The GAM class provides a <a href="https://github.com/lrburack/In-Silico-GAM/wiki/GAM-Class#-collapse_homologs-"> collapse_homologs</a> method that collapses homologous loci into a haploid (single set) version. 
</p>
<p>
Homolog maps are 1 dimensional numpy integer arrays, the same length as your structures. Index <i>i</i> in the homolog map corresponds to locus <i>i</i> in the structure. If index <i>i</i> in the homolog map has value <i>j</i>, locus <i>i</i> is mapped to position <i>j</i> in the collapsed version. If two loci <i>i<sub>1</sub></i> and <i>i<sub>2</sub></i> have the same value <i>j</i> in the homolog map, then they will be treated as indistinguishable. That is, if either locus <i>i<sub>1</sub></i> or <i>i<sub>2</sub></i> was detected, locus <i>j</i> in the collapsed version will be detected. The collapse function assumes that all integers between 0 and the maximum appear at least once in the homolog map. If this is not the case, you will observe gaps to which no loci from the structure were mapped.
</p>
<h4> Some examples </h4>
<p>
1. This homolog map would have no effect, because each locus is mapped to itself:
</p>

```python
homolog_map = np.arange(len(structure)) # ==> [0, 1, 2,..., # of beads - 1]
```

<p>
2. The genome is 1000 beads long, diploid. Chromosome 1 is 200 beads long, and chromosome 2 is 300 beads long. In the structure array, chromosomes appear in this order: chr1, chr2, chr1 homolog, chr2 homolog
</p>

```python
homolog_map = np.concatenate((
    np.arange(200),         # chr1
    np.arange(200, 500),    # chr2
    np.arange(200),         # chr1 homolog
    np.arange(200, 500)     # chr2 homolog
))
```
