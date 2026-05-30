# 版本说明书

## 版本配套说明

### 产品版本信息

| 产品名称 | Kunpeng BoostKit |
| :--- | :--- |
| **产品版本** | 26.1.RC1 |
| **软件名称** | rapidjson（Kunpeng RapidJSON优化版） |
| **软件包版本** | 1.0.0 |

### 与操作系统、编译器和CPU配套说明

|操作系统|CPU类型|编译器|
|--|--|--|
|openEuler 22.03 LTS SP3|鲲鹏920处理器|Clang 16.0.6+<br>GCC 9.0+|
|openEuler 24.03 LTS SP3|鲲鹏920处理器|Clang 16.0.6+<br>GCC 9.0+|
|openEuler 22.03 LTS SP3|鲲鹏950处理器|Clang 16.0.6+<br>GCC 9.0+|
|openEuler 24.03 LTS SP3|鲲鹏950处理器|Clang 16.0.6+<br>GCC 9.0+|

## 版本更新说明

### V1.0.0

**新增特性**

|特性描述|更新说明|
|--|--|
|新增字符串解析优化|针对 `reader.h` 中 `EncodedInputStream<UTF8<>, MemoryStream>` 到 `StackStream<char>` 的字符串扫描与拷贝路径增加快速实现，在未开启编码校验时批量处理连续非转义字符串片段。|
|新增字符串序列化优化|针对 `writer.h` 中 `Writer<StringBuffer>::WriteString` 增加特化路径，通过连续非转义字符串扫描、批量拷贝和NEON/SSE向量化检测减少逐字符写入开销。|
