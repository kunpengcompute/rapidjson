# Quick Start

This document describes how to use the RapidJSON optimized for Kunpeng to process JSON data. Before performing the operations described in this document, ensure that the RapidJSON optimized for Kunpeng has been installed. For details about the installation procedure, see [Installation Guide](./installation_guide.md).

After the installation is successful, the generated files are stored in the installation directory. The following uses `/path/to/install/rapidjson-bin` as an example.

```text
/path/to/install/rapidjson-bin/
├── include/
│   └── rapidjson/                # RapidJSON header files
│       ├── document.h            # DOM API
│       ├── reader.h              # SAX parser
│       ├── writer.h              # JSON writer
│       └── stringbuffer.h        # String output buffer
└── lib/ or lib64/
    └── cmake/RapidJSON/          # CMake configurations
```

## Configuring Environment Variables

RapidJSON is a header-only library, so you only need to include the header file path when using it.

Set the environment variables as follows:

```bash
# Assume that the installation directory is /path/to/install/rapidjson-bin.
export RAPIDJSON_HOME=/path/to/install/rapidjson-bin
export CPLUS_INCLUDE_PATH=${RAPIDJSON_HOME}/include:${CPLUS_INCLUDE_PATH}
```

## Generating C++ Sample Code

Create an `example.cc file` with the following content:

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

## RapidJSON Generation Results

### C++ Parsing and Serialization Sample Code

In the above example, `Document::Parse` is responsible for parsing JSON strings, while `Writer<StringBuffer>` handles re-serializing the DOM back into JSON text. The version optimized for Kunpeng utilizes fast paths during UTF-8 memory input parsing and `StringBuffer` string output.

### Compiling and Running

1. Compile the code (assuming it is installed in `/path/to/install/rapidjson-bin`).

   ```bash
   g++ -std=c++11 example.cc \
       -I/path/to/install/rapidjson-bin/include \
       -O3 \
       -o example
   ```

2. Run the executable.

   ```bash
   ./example
   ```

3. Example output:

   ```json
   {"project":"rapidjson","stars":11,"optimized":true}
   ```

## Common Operations

**DOM Query and Modification**

RapidJSON allows you to query and modify JSON objects through the DOM API.

```cpp
rapidjson::Document d;
d.Parse("{\"name\":\"kunpeng\",\"count\":1}");

if (d.HasMember("count") && d["count"].IsInt()) {
    d["count"].SetInt(d["count"].GetInt() + 1);
}
```

**Using SAX Writer to Output JSON**

`Writer` is suitable for generating JSON text directly, reducing the overhead of intermediate DOM objects.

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
