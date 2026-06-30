# Release Notes

## Version Mapping

### Product Information

<a name="table62675726"></a>
<table><tbody><tr id="row41561572"><th class="firstcol" valign="top" width="42.17%" id="mcps1.1.3.1.1"><p id="p11044137"><a name="p11044137"></a><a name="p11044137"></a>Product Name</p>
</th>
<td class="cellrowborder" valign="top" width="57.830000000000005%" headers="mcps1.1.3.1.1 "><p id="p1597721693713"><a name="p1597721693713"></a><a name="p1597721693713"></a>Kunpeng BoostKit</p>
</td>
</tr>
<tr id="row24726251"><th class="firstcol" valign="top" width="42.17%" id="mcps1.1.3.2.1"><p id="p56669300"><a name="p56669300"></a><a name="p56669300"></a>Product Version</p>
</th>
<td class="cellrowborder" valign="top" width="57.830000000000005%" headers="mcps1.1.3.2.1 "><p id="p11923034"><a name="p11923034"></a><a name="p11923034"></a><span id="text189831542174711"><a name="text189831542174711"></a><a name="text189831542174711"></a>26.1.RC1</span></p>
</td>
</tr>
<tr id="row1930811171892"><th class="firstcol" valign="top" width="42.17%" id="mcps1.1.3.3.1"><p id="p2030912172097"><a name="p2030912172097"></a><a name="p2030912172097"></a>Software Name</p>
</th>
<td class="cellrowborder" valign="top" width="57.830000000000005%" headers="mcps1.1.3.3.1 "><p id="p1730912179911"><a name="p1730912179911"></a><a name="p1730912179911"></a>RapidJSON (Kunpeng optimized)</p>
</td>
</tr>
<tr id="row1930811171892"><th class="firstcol" valign="top" width="42.17%" id="mcps1.1.3.3.1"><p id="p2030912172097"><a name="p2030912172097"></a><a name="p2030912172097"></a>Software Version</p>
</th>
<td class="cellrowborder" valign="top" width="57.830000000000005%" headers="mcps1.1.3.3.1 "><p id="p1730912179911"><a name="p1730912179911"></a><a name="p1730912179911"></a>v1.0.0</p>
</td>
</tr>
</tbody>
</table>

### OS, Compiler, and CPU

|OS|CPU|Compiler|
|--|--|--|
|openEuler 22.03 LTS SP3|Kunpeng 920 processor|Clang 16.0.6+<br>GCC 9.0+|
|openEuler 24.03 LTS SP3|Kunpeng 920 processor|Clang 16.0.6+<br>GCC 9.0+|
|openEuler 22.03 LTS SP3|Kunpeng 950 processor|Clang 16.0.6+<br>GCC 9.0+|
|openEuler 24.03 LTS SP3|Kunpeng 950 processor|Clang 16.0.6+<br>GCC 9.0+|

## Change Description

### V1.0.0

**New Features**

|Feature|Description|
|--|--|
|String parsing optimization|Adds a fast implementation for the string scan and copy path from `EncodedInputStream<UTF8<>, MemoryStream>` to `StackStream<char>` in `reader.h`, enabling batch processing of contiguous unescaped string segments when encoding validation is disabled.|
|String serialization optimization|Adds a specialization path for `Writer<StringBuffer>::WriteString` in `writer.h`, reducing per-character write overhead through contiguous unescaped string scan, batch copy, and NEON/SSE vectorization detection.|

## Documentation

### V1.0.0 Documentation

<a name="table41916133"></a>
<table><thead align="left"><tr id="row28804032"><th class="cellrowborder" valign="top" width="45.019999999999996%" id="mcps1.1.4.1.1"><p id="p4697041"><a name="p4697041"></a><a name="p4697041"></a>Document Name</p>
</th>
<th class="cellrowborder" valign="top" width="38.019999999999996%" id="mcps1.1.4.1.2"><p id="p44916036"><a name="p44916036"></a><a name="p44916036"></a>Description</p>
</th>
<th class="cellrowborder" valign="top" width="16.96%" id="mcps1.1.4.1.3"><p id="p14320308"><a name="p14320308"></a><a name="p14320308"></a>Delivery Method</p>
</th>
</tr>
</thead>
<tbody><tr id="row19094280"><td class="cellrowborder" valign="top" width="45.019999999999996%" headers="mcps1.1.4.1.1 "><p id="p1341193722116"><a name="p1341193722116"></a><a name="p1341193722116"></a>Release Notes</p>
</td>
<td class="cellrowborder" valign="top" width="38.019999999999996%" headers="mcps1.1.4.1.2 "><p id="p2042183752117"><a name="p2042183752117"></a><a name="p2042183752117"></a>Provides basic information and feature updates for each release of the Kunpeng-optimized RapidJSON.</p>
</td>
<td class="cellrowborder" valign="top" width="16.96%" headers="mcps1.1.4.1.3 "><p id="p548410506233"><a name="p548410506233"></a><a name="p548410506233"></a>Open-source repository</p>
</td>
</tr>
<tr id="row1941037152117"><td class="cellrowborder" valign="top" width="45.019999999999996%" headers="mcps1.1.4.1.1 "><p id="p5143115122016"><a name="p5143115122016"></a><a name="p5143115122016"></a>Installation Guide</p>
</td>
<td class="cellrowborder" valign="top" width="38.019999999999996%" headers="mcps1.1.4.1.2 "><p id="p1914345202019"><a name="p1914345202019"></a><a name="p1914345202019"></a>Provides detailed guidance on environment configuration, compilation, and installation for RapidJSON code optimized for Kunpeng.</p>
</td>
<td class="cellrowborder" valign="top" width="16.96%" headers="mcps1.1.4.1.3 "><p id="p84831950142316"><a name="p84831950142316"></a><a name="p84831950142316"></a>Open-source repository</p>
</td>
</tr>
<tr id="row3022037152117"><td class="cellrowborder" valign="top" width="45.019999999999996%" headers="mcps1.1.4.1.1 "><p id="p30143115122016"><a name="p30143115122016"></a><a name="p30143115122016"></a>Quick Start</p>
</td>
<td class="cellrowborder" valign="top" width="38.019999999999996%" headers="mcps1.1.4.1.2 "><p id="p301914345202019"><a name="p301914345202019"></a><a name="p301914345202019"></a>Provides a quick start example and compilation/running instructions for RapidJSON optimized for Kunpeng.</p>
</td>
<td class="cellrowborder" valign="top" width="16.96%" headers="mcps1.1.4.1.3 "><p id="p3084831950142316"><a name="p3084831950142316"></a><a name="p3084831950142316"></a>Open-source repository</p>
</td>
</tr>
<tr id="row30220371521"><td class="cellrowborder" valign="top" width="45.019999999999996%" headers="mcps1.1.4.1.1 "><p id="p30143115122016"><a name="p30143115122016"></a><a name="p30143115122016"></a>API Reference</p>
</td>
<td class="cellrowborder" valign="top" width="38.019999999999996%" headers="mcps1.1.4.1.2 "><p id="p301914345202019"><a name="p301914345202019"></a><a name="p301914345202019"></a>Provides descriptions and definitions of APIs for string parsing and serialization optimization.</p>
</td>
<td class="cellrowborder" valign="top" width="16.96%" headers="mcps1.1.4.1.3 "><p id="p3084831950142316"><a name="p3084831950142316"></a><a name="p3084831950142316"></a>Open-source repository</p>
</td>
</tr>
</tbody>
</table>

### Obtaining Documentation

Visit the [open-source repository](https://gitcode.com/boostkit/rapidjson) to view or download related documents.
