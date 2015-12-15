[Back to Home](https://github.com/SpazeDog/reflect-tools/wiki)

______________________________

Everything starts with `ReflectClass` which is kind of an extended version of Java's `Class`. From here you have an easy access to `Methods`, `Constructors` and `Fields` within classes and tools to help make it easier and faster to invoke, inject and more...

Unlike Java's `Class`, the `ReflectClass` can also store and handle `Receivers` to be used when invoking instances. It can search for `Members` and `Sub-Classes` (Static and Non-Static) in `Super Classes` and `Parent Classes/Instances`, while automatically adapting `Receivers` so that they can be used on them. This makes `ReflectTools` a very powerful and easy tool to work with. 

**Example 1**

```java
class ClassToReflect {
    public class InnerClass {

    }

    private String mString = "Call this from the inner class";

    public String ReturnString(String stringToReturn) {
        return stringToReturn;
    }
}

// Instantiate and store the instance
ReflectClass rclass = ReflectClass.instantiateClass(ClassToReflect.class);

// Call the ReturnString method
String output = rclass.invokeMethod("ReturnString", "Return this string");

// Instantiate a non-static inner class
ReflectClass iclass = rclass.getNestedInstantiated("InnerClass");

// Call outer member from the inner class
String innerOutput = iclass.getFieldValue("mString");
```

The above examples uses shortcuts via `ReflectClass`, but there are actually specific classes for `Methods`, `Constructors` and `Fields`. Each of them references the `ReflectClass` that created them and as such, can also use the `Receiver` attached, if any. `ReflectTools` works on both object and static calls and it does not have any specific tools for each. Everything is done via shared tools which will automatically adapt to whatever task they are requested to perform. 

**Example 2**

```java
// Find class by name
ReflectClass rclass = ReflectClass.fromName("some.restricted.Class");

// Find a method within this class
ReflectMethod rmethod = rclass.findMethod("methodName", String.class, "some.restricted.DataType");

// Invoke this static method (We have no receiver attached, so we can only make static calls)
Object result = rmethod.invoke(arg1, arg2);

// Find a constructor without parameters
ReflectConstructor rConstructor = rclass.findConstructor();

// Invoke the constructor and add the instance as a receiver to the current `ReflectClass` instance.
rConstructor.invoke(Result.RECEIVER);

// Invoke a non-static method (Now we have a receiver attached)
rclass.invokeMethod("someMethod");
```

As you can see in the above example, searching for Members with specific parameter types does not only except `Class` types. You can also parse the complete class name as a string and have ReflectTools look it up via reflection. This is useful when parsing hidden/restricted data types. 