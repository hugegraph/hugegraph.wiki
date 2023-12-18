This wiki is intended to supplement the details not explicitly covered in [Apache Release Considerations](https://github.com/apache/incubator-hugegraph/wiki/Apache%E5%8F%91%E7%89%88%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9).

# Q1: 何时需要发布二进制包

发布二进制包通常是为了方便用户在不需要构建源代码的情况下快速部署和使用软件

一般需要发布二进制包的都是需要「进程化」运行的

在 Apache 1.2.0 发版中，存在一些发布了源码包但是没有发布二进制包的模块:

1. https://github.com/apache/incubator-hugegraph-commons: 仅作为一个普通的 jar/maven 依赖
2. https://github.com/apache/incubator-hugegraph-toolchain/tree/master/hugegraph-client: 仅作为一个普通的 jar/maven 依赖
3. https://github.com/apache/incubator-hugegraph-computer: 没啥人用, 且二进制发布易引入问题

