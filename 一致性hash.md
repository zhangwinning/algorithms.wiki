一致性hash 
【问题】有一个 key-value 集合。也有一些服务器存储 key-value。可能是  memcached, Redis, MySQL。我想要分发这些 key 到服务器，但是要确保能够通过服务器再次找到。但是不想全局扫描服务器。

一种方式称为取模hash(mod-N hash)
```
server := serverList[hash(key) % N]
```
这种方式有以下优势
* 容易理解
* 计算快，省CPU
这种方式但是有明显的劣势。比如增减机器时，放置在服务器上的数据要重新分配，数据迁移代价较高。
于是一致性hash 引入



[algorithmic](https://medium.com/@dgryski/consistent-hashing-algorithmic-tradeoffs-ef6b8e2fcae8)

[code](https://github.com/golang/groupcache)