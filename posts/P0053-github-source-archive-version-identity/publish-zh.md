### 1/4

1/4 从 GitHub 分支或标签链接下载源码 ZIP，日后再下载时，内容可能已经不同：这些名字可以指向另一个提交。同一个下载链接，不足以证明两个人拿到同一个版本。

https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives

### 2/4

2/4 想查看分支当前内容，分支快照就合理；交接一个已约定版本，应固定提交 ID。后者的代价也明确：后来的修复不会自动加入。两种选择服务不同任务，取得的都是源码快照。

### 3/4

3/4 2023 年，GitHub 一次 gzip 压缩调整使归档校验值改变，但包内文件没变，随后该调整被回滚。当前文档仍允许压缩方式变化。源码版本相同，不意味着压缩包字节永远相同。

https://github.blog/open-source/git/update-on-the-future-stability-of-source-code-archives-and-hashes/

### 4/4

4/4 下载设计应让人分清：我要当前源码、指定提交的源码，还是某个确切文件包？用提交记录版本；若要保留确切包体，就保存下载文件及其校验值。校验值对应的对象，也应写清楚。
