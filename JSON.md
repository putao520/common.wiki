# JSONArray
```java
void writeJSONString(Collection collection, Writer out)
```
*将列表编码为JSON文本并将其写入输出*

------------

```java
JSONObject getJson(int idx)
```
*获取json，返回设置参数索引的json对象*

------------

```java
JSONArray getJsonArray(int idx)
```
*获取json，返回设置参数索引的json数组*

------------

```java
String getString(int idx)
```
*获取json，返回设置参数索引的json字符串*

------------

```java
int getInt(int idx)
```
*获取json，返回设置参数索引的json INT*

------------

```java
long getLong(int idx)
```
*获取json，返回设置参数索引的json long*

------------

```java
float  getFloat(int idx)
```
*获取json，返回设置参数索引的json float *

------------

```java
double  getDouble (int idx)
```
*获取json，返回设置参数索引的json double *

------------

```java
void writeJSONString(Writer out)
```
*写json串*

------------

```java
String toJSONString(Collection collection)
```
*到json串，参数任意数据类型，返回字符串*

------------

```java
void writeJSONString(byte[] array, Writer out)
```
*写json串，参数字节数组*

------------

```java
String toJSONString(byte[] array)
```
*到json字符串，参数字节数组*

------------

```java
void writeJSONString(short[] array, Writer out)
```
*写json串，参数短整数数组*

------------

```java
String toJSONString(short[] array)
```
*到json串，参数短整数数组*

------------

```java
writeJSONString(int[] array, Writer out)
```
*写json串，参数整数数组*

------------

```java
String toJSONString(int[] array)
```
*到json串，参数整数数组*

------------

```java
void writeJSONString(long[] array, Writer out)
```
*写json串，参数长整数数组*

------------

```java
String toJSONString(long[] array)
```
*到json串，参数长整数数组*

------------

```java
writeJSONString(float[] array, Writer out)
```
*写json串，参数浮点数组*

------------

```java
String toJSONString(long[] array)
```
*到json串，参数浮点数组*

------------

```java
void writeJSONString(double[] array, Writer out)
```
*写json串，参数双精度小数数组*

------------

```java
String toJSONString(double[] array)
```
*到json串，参数双精度小数数组*

------------

```java
void writeJSONString(boolean[] array, Writer out)
```
*写json串，参数bool数组*

------------

```java
String toJSONString(boolean[] array)
```
*到json串，参数bool数组*

------------

```java
void writeJSONString(char[] array, Writer out)
```
*写json串，参数char数组*

------------

```java
String toJSONString(boolean[] array)
```
*到json串，参数char数组*

------------

```java
writeJSONString(Object[] array, Writer out)
```
*写json串，参数对象数组*

------------

```java
String toJSONString(Object[] array)
```
*到json串，参数对象数组*

------------

```java
String toJSONString()
```
*到json串，返回json字符串*

------------

```java
String toString()
```
*到字符串，返回json字符串*

------------

```java
JSONArray adds(V obj)
```
*添加对象，返回json对象*

------------

```java
<T> List<T> toArrayList()
```
*遍历数组列表*

------------

```java
JSONObject mapsByKey(String keyName)
```
*根据一个某特定字段的值,映射行数据到JSON*

------------

```java
JSONArray joinOn(String fieldName, JSONArray foreignArray)
```
*设置连接交集*

------------

```java
joinOn(String ownFieldName, String foreignFieldName, JSONArray foreignArray)
```
*设置连接交集*

------------

```java
joinOn(String ownFieldName, String foreignFieldName, JSONArray foreignArray, boolean save_null_item)
```
*设置连接交集*

------------

```java
final JSONArray addx(Object obj)
```
*添加json对象*

------------

```java
final JSONArray toJSONArray(List<Object> arrayList)
```
*到json数组，参数对象列表数组*

------------

```java
final JSONArray toJSONArray(String str)
```
*到json数组，参数字符串*

------------

```java
final boolean isInvaild(JSONArray array)
```
*json是否有效*

------------

```java
final <T extends Iterable> JSONArray convert(T in)
```
*循环添加json对象*

------------

```java
JSONArray sortJsonArray(String field, int sort)
```
*根据字段排序值 json排序*

------------

```java
JSONArray desc(String field)
```
*根据字段 json降序*

------------

```java
JSONArray asc(String field)
```
*根据字段 json倒序*

------------

```java
JSONArray limit(int no)
```
*根据参数获取指定数量数据*

------------

```java
JSONArray step(int no)
```
*根据参数获取指定步长数据*

------------

```java
JSONArray filter(String field, Function<Object, Boolean> cb)
```
*指定字段过滤数据*

------------

```java
JSONArray mapValue(String field, Function<Object, Object> func)
```
*修改字段对应的值*

------------

```java
JSONArray mapKey( String field , Function<String,String> func)
```
*修改字段对应的值*

------------

```java
JSONArray flatMap(String field)
```
*按照字段，树状展开*

------------

```java
JSONArray then(Function<JSONArray, JSONArray> func)
```
*过滤后替换值（中间过程）*

------------

```java
JSONArray reduce()
```
*整合最后的hash（合并数据）*

------------

```java
 JSONArray mapReduce(String field, Function<JSONArray, JSONArray> reduceFunc)
```
*优化美观？*

------------