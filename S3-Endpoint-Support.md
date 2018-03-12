こんなけ。

https://github.com/prestodb/presto/blob/dc4dbd685f4c9226aab04ceec2dbf9c5cf18eee4/presto-hive/src/main/java/com/facebook/presto/hive/s3/S3ConfigurationUpdater.java#L43
```
    String S3_ENDPOINT = "presto.s3.endpoint";
```

https://github.com/prestodb/presto/blob/5e2e9c45aae7e5bb6bb507b4121c5b0fc51f52ca/presto-hive/src/test/java/com/facebook/presto/hive/s3/TestPrestoS3FileSystem.java#L100
```
        config.set(S3_ENDPOINT, "test.example.endpoint.com");
```