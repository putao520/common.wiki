# AxisWebService
```java
AxisWebService(String wsdlURL)
```
*创建WebService实例*

------------

```java
QName getType(Object value)
```
*对象类型*

------------

```java
AxisWebService addCall(String fName, JSONArray params)
```
*创建WebService服务，传递方法名，json数组参数*

------------
```java
AxisWebService addCall(String fName, JSONObject json)
```
*创建WebService服务，传递方法名，json对象*

------------
```java
Call getCall(String fName)
```
*通过方法名传参获取缓存*

------------
```java
Object call(String fName, Object[] params) 
```
*通过方法名调用方法传递参数*

------------


