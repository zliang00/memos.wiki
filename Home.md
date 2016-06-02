# shell関係
* remoteの自homeをこっちにまるっとバックアップ
```
rsync -a -e ssh remote-IP:/home/myname /home/myname
```

* CPUとかメモリとかが書いてある
```
less /proc/cpuinfo /proc/meminfo
```

* エンディアンとか気にしない
```
od -t x1 file
```

* 10-20行目表示後終了
```
sed -n -e "10,20p" -e "20q" bigfile.txt
```

* 拡張子を一括変換
```
for F in *.txt; do mv $F ${F%.txt}.csv; done
```

* ディレクトリばっさり
```
${FOO##*/}
```

* 拡張子ばっさり
```
${FOO%%.*} 
```

# batch関係
* ディレクトリも削除bat:
```
FOR /D %A IN (foo\baa\Temp\*) DO rmdir /S /Q "%A"
```
batchファイルの中なら %%A にする

# HTMLとか
* 改ページ
```
<hr style="page-break-after: always;">
```

