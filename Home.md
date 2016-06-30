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
* ディレクトリも削除bat
```
FOR /D %A IN (foo\baa\Temp\*) DO rmdir /S /Q "%A"
```
batchファイルの中なら %%A にする

* ディレクトリを掘るバッチファイル
```
SET DIR=c:\temp
FOR %%V IN ( AA BB CC ) DO (
  FOR %%F IN ( %DIR%\%%V\* ) DO (
    @REM %%F：フルパス、%%~nF：ファイル名のみ
    echo %%~nF
  )
)
```

# HTMLとか
* 改ページ
```
<hr style="page-break-after: always;">
```

# excel
* 範囲の uniq 
```
=COUNT(INDEX(1/(MATCH(A1:A1000,A1:A9,)=ROW(A1:A9)),))
```

* link for url/file
```
=HYPERLINK(A1,"LINKNAME")
```

* file exp
```
=CLEAN(RIGHT(SUBSTITUTE(A1,".",REPT(CHAR(9),10)),10))
```

セルの"."をタブ10文字に置換し、後ろ(右)から10文字を抽出し、タブを削除

→ "."から後ろ(右)の拡張子だけ残る


char(9) : TAB

REPT    : 文字の指定回数繰り返し

SUBSTITUTE : 指定セルで、指定文字を、指定回数、置換する

RIGHT : 文字列の後ろから、指定文字数を、抽出

CLEAN : 制御文字（表示されない文字）を削除

* file basename
```
=RIGHT(A1,LEN(A1)-FIND(CHAR(9),SUBSTITUTE(A1,"\",CHAR(9),LEN(A1)-LEN(SUBSTITUTE(A1,"\","")))))
```

LEN : 文字数

FIND : 指定位置(デフォルト先頭)から検索して最初に登場した位置


ディレクトリの区切り文字("\")を削除し、元の文字数との差を得る→"\"の数

"\"の数の位置(一番最後に出てきた"\")をタブに置換

先頭からタブの位置を検索し、元の文字数との差を得る→ファイル名部分長さ

後ろ(右)からファイル名部分の長さを抽出

* file dirname

最後の"\"は除外
```
=LEFT(A1,(FIND(CHAR(9),SUBSTITUTE(A1,"\",CHAR(9),LEN(A1)-LEN(SUBSTITUTE(A1,"\",""))))-1))
```

