## MBGDのRDF化
MBGD更新によって生成されたデータに対してスクリプトを走らせ、RDF(`.ttl`)を生成する。
* `mbgd-prj/rdf/bin/` 以下のPerlスクリプトを用いる。
* RDF中にバージョン番号を含める必要がある場合は、`-r`オプションとして与える。

### オーソロググループのRDF化
dclstファイルが生成されているものとする。それらのファイル群があるディレクトリに移動して、スクリプトを回す。
```
$ ls
default.dclst
tax101571.dclst
tax1016.dclst
tax1041.dclst
...

$ for i in *.dclst; do cat $i | dclst2ttl -r 2020-01 -t ${i/.dclst/} > ../ttl/${i/dclst/ttl} ; done
```

### MySQLのデータのRDF化
MySQLのデータをテーブルとして吐き出したものに対して、スクリプトを走らせRDF(`.ttl`)を生成する。
```
$ echo 'select * from genome' | mysql mbgd_work > genome
$ echo 'select * from assemblies' | mysql mbgd_work > assemblies
$ echo 'select * from pangenomes' | mysql mbgd_work > pangenomes
$ echo 'select * from genome2taxhigher' | mysql mbgd_work > genome2taxhigher
$ echo 'select * from chromosome' | mysql mbgd_work > chromosome
$ echo 'select * from gene' | mysql mbgd_work > gene
```
```
$ cat genome | genome2ttl.organism -r 2020-01 -a assemblies > organism.ttl &
$ cat pangenomes | pangenomes2ttl > pangenomes.ttl
$ cat genome2taxhigher | genome2taxhigher > genome2taxhigher.ttl
$ cat chromosome | chr2ttl.nucseq -r 2020-01 > chromosome.ttl
$ cat gene | gene2ttl -r 2020-01 -d gene.d -g genome 2> gene.err &
```

## 関連するRDF
### TaxonomyのRDF
* DDBJから取得する。日次更新されている。
```
$ curl -LOR https://ddbj.nig.ac.jp/ontologies/taxonomy.ttl
```
これを、グラフ名  http://ddbj.nig.ac.jp/ontologies/taxonomy/ としてロードする。

* 上記の `taxonomy.ttl` には、`Species`や`Genus`などのランクがrootからのどれくらいの深さにあるか、という定義がないので

  * [taxon_rank_depth.ttl](https://github.com/mbgd-prj/rdf/blob/master/ttl/taxon_rank_depth.ttl)

を作って補うことにした。

* また、MBGDのゲノムからTaxonへの直リンクを下記のクエリで生成する。結果はゲノムとTaxonの対応であるが、`mbgd:inTaxon`を述語として `<genome> mbgd:inTaxon <taxon> .` という形に変換すれば、トリプルになる。
```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX taxid: <http://identifiers.org/taxonomy/>
PREFIX taxon: <http://ddbj.nig.ac.jp/ontologies/taxonomy/>
PREFIX mbgd: <http://purl.jp/bio/11/mbgd#>
SELECT ?genome ?taxon
WHERE {
  ?genome a mbgd:CompleteGenome ;
      mbgd:taxon ?taxid .
  ?taxid_new taxon:merged* ?taxid ;
      rdfs:subClassOf* ?taxon .
  FILTER (?taxon != taxid:1) # Omit the top level "root"
}
```
これを　`organisum_in_taxon.ttl` という名前で保存し、
グラフ名 http://mbgd.genome.ad.jp/rdf/resource/organism_in_taxon としてロードする。