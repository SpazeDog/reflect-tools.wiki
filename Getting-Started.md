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
package some.package;

public class Class1 {
    public void callThis() {

    }
}

public class Class2 extends Class1 {

}

/* ------------------------------------
   Java Reflection */

Class<?> clazz = Class.forName("some.package.Class2");
Method callThis = clazz.getDeclaredMethod("callThis");
Class2 receiver = new Class2();

callThis.invoke(receiver);

/*
 * The above will fail because 'callThis' was not declared in 'Class2'
 */

/* ------------------------------------
   ReflectTools */

ReflectClass.instantiateName("some.package.Class2").invokeMethod("callThis");

/*
 * The above will work because ReflectTools works with classes as you normally would. 
 * Anything that you can call/access normally, you can call/access with ReflectTools and some.
 */
```