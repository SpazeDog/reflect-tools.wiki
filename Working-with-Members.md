[Back to Home](https://github.com/SpazeDog/reflect-tools/wiki)

______________________________

ReflectClass is a great class for locating and preparing classes for reflection. However you cannot do much with it without being able to access a class's Members. To enable this the library has 3 `ReflectMember` classes available, namely `ReflectConstructor`, `ReflectMethod` and `ReflectField`. Each of these classes has easy access via `ReflectClass` and will automatically link members to their class and it's receiver.

```java
ReflectMember member = ReflectClass.fromName("some.class").findMethod("name", DataType1.class, "namespace.DataType2");
member.invoke(data1, data2);
``` 

Argument types can be parsed in two ways. 

1. Parse the Class or TYPE
2. Parse a string representation that ReflectTools will translate

If you don't need to repeatably invoke a member, you can do a quick invoke directly from the ReflectClass instance. 

```java
ReflectClass.fromName("some.class").invokeMethod("name", data1, data2);
```

In this case ReflectClass will automatically resolve the datatypes for you and locate the proper method. 

ReflectClass has methods for locating or invoking all it's members, for example fields. 

```java
DataType field = ReflectClass.fromName("some.class").getFieldValue("name");
```

**Documentation**

Checkout the [Full Documentation Page](https://spazedog.github.io/reflect-tools/3.x/index.html) for further details.