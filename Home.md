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
