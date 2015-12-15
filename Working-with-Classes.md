[Back to Home](https://github.com/SpazeDog/reflect-tools/wiki)

______________________________

ReflectClass is not just an extended concept of Java's `Class`, But more like being in a reflected state of a class or instance. Let's explain this with some code examples. 

```java
class MyClass extends MyBaseClass {
    DataType mProperty;

    void myMethod() {}

    class MyInnerClass {
        void myInnerMethod() {}
    }
}
```

From the above example, the class `MyInnerClass` is also part of the class `MyClass`. Any code placed in `myInnerMethod` can invoke `myMethod` and access data in `mProperty`. Both `MyClass` and `MyInnerClass` can also access Members from `MyBaseClass`. It makes sense that using `MyInnerClass` as receiver, we should be able to do the same with reflection without hassle. 

ReflectClass works as a reflected instance. Ones you attach a `Class` to it, it can access anything that the class would normally have access to and more. If you attach a receiver to it also, ReflectClass and it's Member classes will automatically adapt the receiver to match the need.

Let's take another example, still using the above as base. 

```java
// clazz now points to MyClass and has a receiver attached to it because we choose to instantiate it
ReflectClass clazz = ReflectClass.instantiateClass(MyClass.class);
```

The variable `clazz` is now able to access anything in the `MyClass` hierarchy. We can for example use it to instantiate the inner class. 

```java
ReflectClass innerClazz = clazz.getNestedInstantiated("MyInnerClass");
```

The variable `innerClazz` is able to access anything from the `MyInnerClass` hierarchy, this includes everything from `MyClass`, because the inner class is not static. 

```java
innerClazz.invokeMethod("myMethod");
```

The above will work because the `MyClass` hierarchy is part of the `MyInnerClass` hierarchy.


**IPC**

Android has a lot of useful services. Problem is that many of their AIDL defined methods are hidden. Attaching `Binder` objects to AIDL interfaces is easy with ReflectTools. And with Android internal Binders it is even easier as you can parse the name of the service. 

```java
ReflectClass statusBar = ReflectClass.fromName("com.android.internal.statusbar.IStatusBarService").bindInterface("statusbar");
```

The above is just an example. It will not work in newer Android versions because the `com.android.internal` namespace has been restricted. You will need [injection](https://github.com/SpazeDog/reflect-tools/wiki/Code-Injection) to access it.


**Dynamic Receivers**

There might come situations where you do not want to or can't store a receiver. In this case you can add a listener to the ReflectClass instance that will be invoked whenever a receiver is required (accessing non-static members). 

```java
ReflectClass clazz = // Some instance
clazz.setReceiverListener(new OnClassReceiverListener(){
    @Overwrite
    public Object onRequestReceiver(ReflectClass reflectClass) {
        // Return a receiver for this class hierarchy
    }
});
```

**Documentation**

ReflectClass is a very powerful tool. The above only covers the very basics of what it can do. You can find all the information that you need from the [Full Documentation Page](https://spazedog.github.io/reflect-tools/3.x/index.html).