## RDF化
* このレポジトリの`mbgd-prj/rdf/bin/` 以下にあるPerlスクリプトを用いる。
* MBGD更新によって生成されたデータに対してスクリプトを走らせ、RDF(`.ttl`)を生成する。
* RDF中にバージョン番号を含める必要がある場合は、`-r`オプションとして与える。

### dclstファイルのRDF化
dclstファイルのあるディレクトリに移動し、`bin/dclst2ttl`を実行する。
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
MySQLのデータをテーブルとして吐き出す。
```
$ echo 'select * from genome' | mysql -umbgd_readonly -pmbgd_login mbgd_work > genome
$ echo 'select * from assemblies' | mysql -umbgd_readonly -pmbgd_login mbgd_work > assemblies
$ echo 'select * from pangenomes' | mysql -umbgd_readonly -pmbgd_login mbgd_work > pangenomes
$ echo 'select * from genome2taxhigher' | mysql -umbgd_readonly -pmbgd_login mbgd_work > genome2taxhigher
$ echo 'select * from chromosome' | mysql -umbgd_readonly -pmbgd_login mbgd_work > chromosome
$ echo 'select * from gene' | mysql -umbgd_readonly -pmbgd_login mbgd_work > gene
```
スクリプトを使ってRDF(`.ttl`)にする。
```
$ cat genome | genome2ttl.organism -r 2020-01 -a assemblies > organism.ttl &
$ cat pangenomes | pangenomes2ttl > pangenomes.ttl
$ cat genome2taxhigher | genome2taxhigher > genome2taxhigher.ttl
$ cat chromosome | chr2ttl.nucseq -r 2020-01 > chromosome.ttl
$ cat gene | gene2ttl -r 2020-01 -d gene.d -g genome 2> gene.err &
```
