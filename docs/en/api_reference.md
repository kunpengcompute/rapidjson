# API Reference

## Functions

[**Table 1** String optimization functions](#string-optimization-functions) lists the functions for optimizing RapidJSON string parsing and serialization.

**Table 1** String optimization functions<a id="string-optimization-functions"></a>

|Name|Description|
|--|--|
|ScanCopyUnescapedString|Fast path for contiguous unescaped string scan and batch copy targeting UTF-8 memory input streams.|
|ScanUnescapedString|Scans for the position of the first character that requires escaping or is an invalid control character within a string.|
|CopyStringRange|Writes contiguous ordinary string segments into a `StringBuffer` in batches.|
|CopyUnescapedString|Copies contiguous unescaped strings using SSE/NEON or scalar paths depending on platform capabilities.|
|Writer<StringBuffer\>::WriteString|Specialization implementation of string serialization targeting `StringBuffer` output.|

## Function Definitions

### ScanCopyUnescapedString

**Function Usage**

Scans for contiguous unescaped string segments and copies them into the parsing stack all at once, targeting the parsing path from `EncodedInputStream<UTF8<>, MemoryStream>` to `StackStream<char>`.

**Function Syntax**

```cpp
static RAPIDJSON_FORCEINLINE void ScanCopyUnescapedString(
    EncodedInputStream<UTF8<>, MemoryStream>& is,
    StackStream<char>& os);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|is|UTF-8 encoded memory input stream.|Valid input stream object|Input/Output|
|os|String output stack.|Valid output stack object|Input/Output|

**Return Value**

None. The function updates the current position of the input stream and writes the scanned ordinary string segments into the output stack.

### ScanUnescapedString

**Function Usage**

Scans for contiguous unescaped strings within the range `[p, end)` and stops when encountering a control character, double quote, or backslash.

**Function Syntax**

```cpp
RAPIDJSON_FORCEINLINE inline const char* ScanUnescapedString(
    const char* p,
    const char* end);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|p|Start position of the scan.|Valid pointer|Input|
|end|End position of the scan.|Valid pointer, not less than `p`|Input|

**Return Value**

Returns the position of the first character that requires escaping; if all characters are ordinary characters, returns `end`.

### CopyStringRange

**Function Usage**

Writes a string segment of a specified length into a `StringBuffer`. It uses per-byte copy when the length is small, and uses `std::memcpy` when the length is large.

**Function Syntax**

```cpp
RAPIDJSON_FORCEINLINE inline void CopyStringRange(
    StringBuffer& os,
    const char* src,
    SizeType length);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|os|Output string buffer.|Valid `StringBuffer` object|Input/Output|
|src|Pointer to the source string segment.|Valid pointer|Input|
|length|Copy length.|Non-negative integer|Input|

**Return Value**

None. The function appends the string segment into the output buffer.

### CopyUnescapedString

**Function Usage**

Copies contiguous unescaped string segments into a `StringBuffer`. On platforms that support SSE2/SSE4.2 or NEON, the function performs batch detection of double quotes, backslashes, and control characters.

**Function Syntax**

```cpp
RAPIDJSON_FORCEINLINE inline const char* CopyUnescapedString(
    StringBuffer& os,
    const char* p,
    const char* end);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|os|Output string buffer.|Valid `StringBuffer` object|Input/Output|
|p|Start position of the copy.|Valid pointer|Input|
|end|End position of the copy.|Valid pointer, not less than `p`|Input|

**Return Value**

Returns the position where the copy ends. When a character requiring escaping is encountered, returns the position of that character.

### Writer<StringBuffer\>::WriteString

**Function Usage**

Specialization implementation of string serialization targeting `Writer<StringBuffer>`. The function writes the leading and trailing double quotes of the string, and performs JSON escaping for control characters, double quotes, and backslashes.

**Function Syntax**

```cpp
template<>
inline bool Writer<StringBuffer>::WriteString(
    const char* str,
    SizeType length);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|str|Pointer to the string to be serialized.|Valid pointer|Input|
|length|String length.|Non-negative integer|Input|

**Return Value**

Success: Returns `true`.
