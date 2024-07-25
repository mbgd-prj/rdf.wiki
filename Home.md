
```
$ for i in *.dclst; do cat $i | dclst2ttl -r 2020-01 -t ${i/.dclst/} > ~/work/mbgd_rdf/ttl/${i/dclst/ttl} ; done
```