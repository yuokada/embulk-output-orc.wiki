- [Uri(android.net.Uri)と File(java.io.File) の変換 | UB Lab.](http://www.united-bears.co.jp/blog/archives/2336 "Uri(android.net.Uri)と File(java.io.File) の変換 | UB Lab.")

- [Paths (Java Platform SE 7 )](https://docs.oracle.com/javase/jp/7/api/java/nio/file/Paths.html "Paths (Java Platform SE 7 )")
- [Path (Java Platform SE 7 )](https://docs.oracle.com/javase/jp/7/api/java/nio/file/Path.html "Path (Java Platform SE 7 )")
- [FileSystemProvider (Java Platform SE 7 )](https://docs.oracle.com/javase/jp/7/api/java/nio/file/spi/FileSystemProvider.html "FileSystemProvider (Java Platform SE 7 )")

  ```
  abstract String	getScheme()
  このプロバイダを識別する URI スキームを返します。
  ```

**Paths -> FileSystem -> FileSystemProvider** この流れで取れるのでは？