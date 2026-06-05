# 快速入门

执行本文档操作前确保已安装基于鲲鹏优化的RapidJSON，详细安装步骤请参见《[安装指南](./installation_guide.md)》。

安装成功后，主要生成产物位于安装目录中，如下：`/path/to/install/rapidjson-bin`中为安装后的目录文件。

```text
/path/to/install/rapidjson-bin/
├── include/
│   └── rapidjson/                # RapidJSON头文件
│       ├── document.h            # DOM接口
│       ├── reader.h              # SAX解析器
│       ├── writer.h              # JSON写入器
│       └── stringbuffer.h        # 字符串输出缓冲
└── lib/ 或 lib64/
    └── cmake/RapidJSON/          # CMake配置
```

## 创建JSON数据

创建一个JSON文件来保存结构化数据。示例文件名称`example.json`，文件内容如下。

```json
{
  "project": "rapidjson",
  "stars": 10,
  "features": ["dom", "sax", "writer"],
  "optimized": true
}
```

## 编译示例文件

RapidJSON是Header-only库，使用时只需要包含头文件路径。

设置环境变量如下。

```bash
# 假设安装在 /path/to/install/rapidjson-bin
export RAPIDJSON_HOME=/path/to/install/rapidjson-bin
export CPLUS_INCLUDE_PATH=${RAPIDJSON_HOME}/include:${CPLUS_INCLUDE_PATH}
```

### 生成C++示例代码

创建`example.cc`文件，内容如下。

```cpp
#include "rapidjson/document.h"
#include "rapidjson/stringbuffer.h"
#include "rapidjson/writer.h"
#include <iostream>

int main() {
    const char* json = "{\"project\":\"rapidjson\",\"stars\":10,\"optimized\":true}";

    rapidjson::Document document;
    document.Parse(json);
    if (document.HasParseError()) {
        std::cerr << "parse failed" << std::endl;
        return 1;
    }

    document["stars"].SetInt(document["stars"].GetInt() + 1);

    rapidjson::StringBuffer buffer;
    rapidjson::Writer<rapidjson::StringBuffer> writer(buffer);
    document.Accept(writer);

    std::cout << buffer.GetString() << std::endl;
    return 0;
}
```

## 使用RapidJSON生成的结果

### C++解析与序列化示例代码

上文示例中，`Document::Parse`负责解析JSON字符串，`Writer<StringBuffer>`负责将DOM重新序列化为JSON文本。基于鲲鹏优化的版本会在UTF-8内存输入解析和StringBuffer输出字符串时使用快速路径。

### 编译和运行

1. 编译（假设安装在/path/to/install/rapidjson-bin目录）。

   ```bash
   g++ -std=c++11 example.cc \
       -I/path/to/install/rapidjson-bin/include \
       -O3 \
       -o example
   ```

2. 运行。

   ```bash
   ./example
   ```

3. 输出示例。

   ```json
   {"project":"rapidjson","stars":11,"optimized":true}
   ```

## 常用操作

**DOM查询和修改**

RapidJSON支持通过DOM接口查询和修改JSON对象。

```cpp
rapidjson::Document d;
d.Parse("{\"name\":\"kunpeng\",\"count\":1}");

if (d.HasMember("count") && d["count"].IsInt()) {
    d["count"].SetInt(d["count"].GetInt() + 1);
}
```

**使用SAX Writer输出JSON**

Writer适合直接生成JSON文本，减少中间DOM对象开销。

```cpp
rapidjson::StringBuffer buffer;
rapidjson::Writer<rapidjson::StringBuffer> writer(buffer);

writer.StartObject();
writer.Key("name");
writer.String("kunpeng");
writer.Key("count");
writer.Int(2);
writer.EndObject();

std::cout << buffer.GetString() << std::endl;
```
