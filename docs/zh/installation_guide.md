# 安装指南

本文档提供基于鲲鹏优化的RapidJSON的详细编译安装步骤。

## 环境要求

| 软件 | 版本要求 | 说明 |
| ------ | ---------- | ------ |
| 操作系统 | openEuler 22.03 LTS SP3 | Linux发行版 |
| 编译器 | clang 16.0.6版本及以上<br>GCC 9.0版本及以上 | 支持C++03及以上标准，推荐C++11或更高版本 |
| CMake | 3.5版本及以上 | 构建工具 |
| Git | 2.0版本及以上 | 版本控制 |
| Doxygen | 1.8版本及以上（可选） | 文档生成工具 |

## 获取代码

1. 运行以下命令获取代码。

   ```bash
   git clone -b dev https://gitcode.com/boostkit/rapidjson.git
   cd rapidjson
   ```

2. 如果使用补丁方式集成优化，可先获取上游RapidJSON源码，再应用master分支中的优化补丁。

   ```bash
   git clone https://github.com/Tencent/rapidjson.git
   cd rapidjson
   git checkout 24b5e7a
   git apply /path/to/kunpeng_opti_v1.0.0.patch
   ```

## 编译安装

1. 创建自定义安装目录（可根据实际需求修改路径）。

   ```bash
   mkdir -p /path/to/install/rapidjson-bin
   export RAPIDJSON_INSTALL_DIR=/path/to/install/rapidjson-bin
   ```

2. 配置构建。

   1. 创建构建目录`build`。

      ```bash
      mkdir build
      cd build
      ```

   2. 配置并构建。RapidJSON为Header-only库，安装时主要复制头文件和CMake配置。

      ```bash
      cmake -DCMAKE_BUILD_TYPE=Release \
            -DCMAKE_CXX_FLAGS="-O3" \
            -DCMAKE_INSTALL_PREFIX=${RAPIDJSON_INSTALL_DIR} \
            ..
      ```

3. 编译。

   - 使用所有可用CPU核心并行编译。

     ```bash
     cmake --build . --parallel $(nproc)
     ```

   - 或指定核心数（例如32核）。

      ```bash
      cmake --build . --parallel 32
      ```

4. 安装。

   ```bash
   cmake --install .
   ```

5. 验证安装目录。

    ```bash
    ls -la ${RAPIDJSON_INSTALL_DIR}
    ```

    回显结果如下：

    ```output
    total 16
    drwxr-xr-x.  4 user user 4096 May 30 12:19 .
    drwxr-xr-x. 33 user user 4096 May 30 16:39 ..
    drwxr-xr-x.  3 user user 4096 May 30 12:19 include
    drwxr-xr-x.  3 user user 4096 May 30 12:19 lib
    ```

6. 查看头文件。

   ```bash
   ls -la ${RAPIDJSON_INSTALL_DIR}/include/rapidjson
   ```

   回显结果如下：

   ```output
   -rw-r--r--. 1 user user  ... document.h
   -rw-r--r--. 1 user user  ... reader.h
   -rw-r--r--. 1 user user  ... writer.h
   -rw-r--r--. 1 user user  ... stringbuffer.h
   ```

## 编译选项说明

### CMake常用选项

| 选项 | 默认值 | 说明 |
| ------ | -------- | ------ |
| `-DRAPIDJSON_BUILD_DOC` | OFF | 是否构建文档 |
| `-DRAPIDJSON_BUILD_EXAMPLES` | ON | 是否构建示例 |
| `-DRAPIDJSON_BUILD_TESTS` | ON | 是否构建测试 |
| `-DCMAKE_BUILD_TYPE` | Release | 构建类型（Release/Debug） |
| `-DCMAKE_CXX_FLAGS` | - | 额外编译标志（推荐-O3） |

### 性能优化编译标志

针对ARM架构（鲲鹏处理器）的推荐编译标志。

```bash
cmake -DCMAKE_CXX_FLAGS="-O3 -march=armv8.2-a" ..

# 使能NEON字符串扫描路径（通常在AArch64默认可用）
cmake -DCMAKE_CXX_FLAGS="-O3 -march=armv8.2-a+simd -DRAPIDJSON_NEON" ..
```

## 运行测试

1. 确认当前是否在“build”目录中。

   - 若不在“build”目录中，则使用以下命令进入“build”目录。

     ```shell
     cd build
     ```

   - 若已经在“build”目录中，则继续进行下一步操作。

2. 以下三种方式任选其一执行即可。

   - 运行所有测试。

    ```shell
    ctest --verbose
    ```

   - 运行特定测试。

   ```shell
   ctest -R unittest
   ```

   - 并行运行测试。

   ```shell
   ctest --parallel $(nproc)
   ```

## 修订记录
 
| 文档版本 | 发布日期 | 修改说明 |
| :--- | :--- | :--- |
| 01 | 2026-06-30 | 第一次正式发布。 |
