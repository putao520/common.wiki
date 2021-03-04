# XmlHelper
```java
JSONObject xml2json(Document xmldoc)
```
*xml转json*

------------
```java
JSONObject xml2jsonex(String xmldoc,JSONObject rs)
```
*xml转json*

------------

```java
JSONObject xml2jsonex(Document xmldoc,JSONObject rs)
```
*把xmldoc转换成JSON后添加到rs里*

------------
```java
Document json2xml(String jsonStr)
```
*json字符串转xml*

------------

```java
Document json2xml(JSONObject json)
```
*json对象转xml*

------------

```java
Element appendjson2xml(Element fatherNode,JSONObject json)
```
*json对象转xml，添加操作*

------------


```java
JSONObject chilrenxml2json(Element fatherNode)
```
*通过父节点添加子节点xml转json*

------------

```java
Element newElementCDATA(String nodeName,String nodeValue)
```
*添加CDATA*

------------


```java
Element newElementLong(String nodeName,Long nodeValue)
```
*添加text*

------------


```java
Document string2xml(String xmlString)
```
*字符串转xml*

------------


```java
String xml2string(Document xmldoc)
```
*xml转字符串*

------------


```java
Properties json2Properties(JSONObject json)
```
*json对象存入Properties对象中*
