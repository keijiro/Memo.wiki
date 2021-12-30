各種データのバックアップ方法について。

# 基本戦略

プロジェクト開発中は、それぞれのプロジェクトの都合に合わせて最も簡便な手段を使ってバックアップおよびバージョニングを行なっていく。

Unity プロジェクトであれば GitHub か Plastic SCM を使う。アセット量の多さに合わせてどちらか選択するという感じ（多ければ Plastic を使う）。

動画編集であれば、ローカルの HDD/SDD への単純コピーというアドホックな方法を使うことが多い。

そしてプロジェクト完成後に、アーカイブ用の安価なストレージへ移動を行う。今の所 Google Cloud Storage を主に使用している。

Google Cloud Storage は Nearline や Coldline 等の、アーカイブ専用の安価なストレージクラスが用意されている。プロジェクト完成から長期間経過したプロジェクトはこれらのアーカイブ用クラスへ移動することにより料金を抑えることができる。

……という理屈だが、今の所まだ Nearline/Coldline を使用したことはない。通常のクラスでもさほど高額な負担にはなっていないため。いずれ検討する時期が来るかもしれない。

# Plastic SCM

### Taking a snapshot of a Plastic SCM workspace with tar

On WSL:

```
cat ignore.conf | sed -e s/^/./ | tar -I pigz -c -v --exclude=.plastic -X - -f ../snapshot.tar.gz .
```

### Making a backup of a Plastic SCM repository using the fast-export format

On PowerShell:

```
cm fast-export RepositoryName backup.fast-export
```