**mbgd:TaxonShown**

```
$ c sp.taxid.ancestors l ~/taxid.ancestors_to_show.pl > ~/research/rdf/archive/taxid.601.ttl
$ virt.load nibbtest -f ~/research/rdf/archive/taxid.601.plus.ttl
```

**mbgd:newickTree**
```
$ c cluster.domrefine.size l mbgd.tree2ttl -d cluster.domrefine.newick -t 2016-01_default > ~/default_tree.ttl 2> ~/default_tree.ttl.err &
$ virt.load nibbtest -f ~/research/rdf/archive/mbgd_2016-01/default_tree.ttl -c
```

**genomeからtaxonへの直リンク** 

mbgd:inTaxon
```
$ ./genome_in_taxon.rq > organism_in_taxon.ttl &
$ c organism_in_taxon.ttl l s 's!\t! <http://purl.jp/bio/11/mbgd#inTaxon> !; s/$/ ./' l ow organism_in_taxon.ttl
```
