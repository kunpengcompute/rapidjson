# API参考

本文档介绍RapidJSON的字符串解析与序列化优化函数，面向C++开发者。涵盖非转义字符串扫描、批量拷贝和序列化特化实现等接口，包含参数说明、返回值及函数定义。适用于基于RapidJSON的JSON解析与序列化性能优化场景。

## 函数说明

RapidJSON字符串解析与序列化相关优化函数如[**表 1** 字符串优化函数列表](#字符串优化函数列表)所示。

**表 1** 字符串优化函数列表<a id="字符串优化函数列表"></a>

|名称|说明|
|--|--|
|ScanCopyUnescapedString|针对UTF-8内存输入流的连续非转义字符串扫描和批量拷贝快速路径。|
|ScanUnescapedString|扫描字符串中第一个需要转义或非法控制字符的位置。|
|CopyStringRange|将连续普通字符串片段批量写入`StringBuffer`。|
|CopyUnescapedString|根据平台能力使用SSE/NEON或标量路径复制连续非转义字符串。|
|Writer<StringBuffer\>::WriteString|针对`StringBuffer`输出的字符串序列化特化实现。|

## 函数定义

### ScanCopyUnescapedString

**函数功能**

针对`EncodedInputStream<UTF8<>, MemoryStream>`到`StackStream<char>`的解析路径，扫描连续非转义字符串片段，并一次性拷贝到解析栈中。

**函数定义**

```cpp
static RAPIDJSON_FORCEINLINE void ScanCopyUnescapedString(
    EncodedInputStream<UTF8<>, MemoryStream>& is,
    StackStream<char>& os);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|is|UTF-8编码内存输入流。|有效输入流对象|输入/输出|
|os|字符串输出栈。|有效输出栈对象|输入/输出|

**返回值**

无返回值。函数会更新输入流当前位置，并将扫描到的普通字符串片段写入输出栈。

### ScanUnescapedString

**函数功能**

扫描`[p, end)`范围内的连续非转义字符串，遇到控制字符、双引号或反斜杠时停止。

**函数定义**

```cpp
RAPIDJSON_FORCEINLINE inline const char* ScanUnescapedString(
    const char* p,
    const char* end);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|p|扫描起始位置。|有效指针|输入|
|end|扫描结束位置。|有效指针，且不小于p|输入|

**返回值**

返回第一个需要转义处理的位置；如果全部为普通字符，则返回 `end`。

### CopyStringRange

**函数功能**

将指定长度的字符串片段写入`StringBuffer`。当长度较小时使用逐字节拷贝，长度较大时使用`std::memcpy`。

**函数定义**

```cpp
RAPIDJSON_FORCEINLINE inline void CopyStringRange(
    StringBuffer& os,
    const char* src,
    SizeType length);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|os|输出字符串缓冲区。|有效`StringBuffer`对象|输入/输出|
|src|源字符串片段指针。|有效指针|输入|
|length|拷贝长度。|非负整数|输入|

**返回值**

无返回值。函数将字符串片段追加写入输出缓冲区。

### CopyUnescapedString

**函数功能**

复制连续非转义字符串片段到`StringBuffer`。在支持SSE2/SSE4.2或NEON的平台上，函数会批量检测双引号、反斜杠和控制字符。

**函数定义**

```cpp
RAPIDJSON_FORCEINLINE inline const char* CopyUnescapedString(
    StringBuffer& os,
    const char* p,
    const char* end);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|os|输出字符串缓冲区。|有效`StringBuffer`对象|输入/输出|
|p|复制起始位置。|有效指针|输入|
|end|复制结束位置。|有效指针，且不小于p|输入|

**返回值**

返回复制结束位置。当遇到需要转义的字符时，返回该字符位置。

### Writer<StringBuffer\>::WriteString

**函数功能**

针对`Writer<StringBuffer>`的字符串序列化特化实现。函数会写入字符串首尾双引号，并对控制字符、双引号和反斜杠执行JSON转义。

**函数定义**

```cpp
template<>
inline bool Writer<StringBuffer>::WriteString(
    const char* str,
    SizeType length);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|str|待序列化字符串指针。|有效指针|输入|
|length|字符串长度。|非负整数|输入|

**返回值**

成功返回`true`。

## 修订记录
 
| 文档版本 | 发布日期 | 修改说明 |
| :--- | :--- | :--- |
| 01 | 2026-06-30 | 第一次正式发布。 |
