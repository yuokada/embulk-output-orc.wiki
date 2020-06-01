[Upgrade embulk\-output\-orc to 0\.4\.0 by yuokada · Pull Request \#22 · yuokada/embulk\-output\-orc](https://github.com/yuokada/embulk-output-orc/pull/22)

依存性解決するまでのメモ書き。

- [org\.apache\.hadoop : hadoop\-hdfs : 3\.2\.1 \- The Central Repository Search Engine](https://search.maven.org/artifact/org.apache.hadoop/hadoop-hdfs/3.2.1/jar)
- [Maven Repository: org\.apache\.hadoop » hadoop\-aws » 3\.2\.1](https://mvnrepository.com/artifact/org.apache.hadoop/hadoop-aws/3.2.1)

依存関係を眺めながら解決をしていくしかない。

- emembulk-output-orcのコードの方も改修が必要かな。


### 2020/05/30

Hmm...

```
~/w/I/embulk-output-orc ❯❯❯ ./gradlew test

> Task :compileScala
Pruning sources from previous analysis, due to incompatible CompileSetup.
/Users/yuokada/works/IdeaProjects/embulk-output-orc/src/main/scala/org/embulk/output/orc/OrcColumnVisitor.scala:8: Class org.apache.hadoop.io.Writable not found - continuing with a stub.
class OrcColumnVisitor(val reader: PageReader, val batch: VectorizedRowBatch, val i: Integer) extends ColumnVisitor {
                                                          ^
one error found

> Task :compileScala FAILED

FAILURE: Build failed with an exception.
```

`hive-storage-api` がエラーの原因らしいのでこれに依存しているものを調べる。
```
~/w/I/embulk-output-orc ❯❯❯ ./gradlew dependencyInsight --configuration compile --dependency hive-storage-api 
Starting a Gradle Daemon, 1 busy and 1 incompatible Daemons could not be reused, use --status for details

> Task :dependencyInsight
org.apache.hive:hive-storage-api:2.7.1
   variant "runtime" [
      org.gradle.status          = release (not requested)
      org.gradle.usage           = java-runtime (not requested)
      org.gradle.libraryelements = jar (not requested)
      org.gradle.category        = library (not requested)
   ]

org.apache.hive:hive-storage-api:2.7.1
\--- org.apache.orc:orc-core:1.5.10
     \--- compile

A web-based, searchable dependency report is available by adding the --scan option.

BUILD SUCCESSFUL in 38s
1 actionable task: 1 executed
```

`provided` なのか新しいバージョンが使えそうではある。

```
~/w/I/embulk-output-orc ❯❯❯ ./gradlew dependencyInsight --configuration compile --dependency hive-storage-api

> Task :dependencyInsight
org.apache.hive:hive-storage-api:2.7.2
   variant "runtime" [
      org.gradle.status          = release (not requested)
      org.gradle.usage           = java-runtime (not requested)
      org.gradle.libraryelements = jar (not requested)
      org.gradle.category        = library (not requested)
   ]
   Selection reasons:
      - By conflict resolution : between versions 2.7.2 and 2.7.1

org.apache.hive:hive-storage-api:2.7.2
\--- compile

org.apache.hive:hive-storage-api:2.7.1 -> 2.7.2
\--- org.apache.orc:orc-core:1.6.3
     \--- compile

A web-based, searchable dependency report is available by adding the --scan option.

BUILD SUCCESSFUL in 30s
1 actionable task: 1 executed
```


Hadoop ３系にアップグレードするのはORCがボトルネックとなって難しい感じだな。。。
- [Maven Repository: org\.apache\.hadoop » hadoop\-aws » 3\.2\.1](https://mvnrepository.com/artifact/org.apache.hadoop/hadoop-aws/3.2.1)
- [Maven Repository: org\.apache\.hadoop » hadoop\-aws » 2\.10\.0](https://mvnrepository.com/artifact/org.apache.hadoop/hadoop-aws/2.10.0)
- [Maven Repository: org\.apache\.hadoop » hadoop\-aws » 3\.1\.1](https://mvnrepository.com/artifact/org.apache.hadoop/hadoop-aws/3.1.1)

Hadoop awsだけアップグレードするって選択肢はあるんだろうか？
- [apache spark \- hadoop aws versions compatibility \- Stack Overflow](https://stackoverflow.com/questions/49500842/hadoop-aws-versions-compatibility)


- [Hadoop 3: Comparison with Hadoop 2 and Spark \| ActiveWizards: data science and engineering lab](https://activewizards.com/blog/hadoop-3-comparison-with-hadoop-2-and-spark/)
- [Comparison Between Hadoop 2\.x vs Hadoop 3\.x \- DataFlair](https://data-flair.training/blogs/hadoop-2-x-vs-hadoop-3-x-comparison/)
- [Hadoop 2 vs Hadoop 3 \- Why You Should Work on Hadoop Latest Version \- DataFlair](https://data-flair.training/blogs/hadoop-2-vs-hadoop-3/)

- [S3の署名バージョン2 廃止に対応する方法を調べてみた（Embulk S3プラグイン編） – サーバーワークスエンジニアブログ](http://blog.serverworks.co.jp/tech/2019/04/17/s3-sigv2-to-sigv4-embulk-input-s3/)

    - [mapreduce \- Fixing java\.lang\.NoSuchMethodError: com\.amazonaws\.util\.StringUtils\.trim \- Stack Overflow](https://stackoverflow.com/questions/51315605/fixing-java-lang-nosuchmethoderror-com-amazonaws-util-stringutils-trim)
    - [java\.lang\.NoSuchMethodError: com\.amazonaws\.util\.StringUtils\.lowerCase · Issue \#654 · aws/aws\-sdk\-java](https://github.com/aws/aws-sdk-java/issues/654)