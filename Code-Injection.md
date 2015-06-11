[Back to Home](https://github.com/SpazeDog/reflect-tools/wiki)

______________________________

`ReflectTools` has an abstraction layer for working with code injection using multiple mechanisms such as Xposed Framework and Cydia Substrate. 

**Declaring a Module** 

The first thing to do, is to declare your module in the `AndroidManifest.xml` file. Sadly this is the one thing where we cannot make any abstraction. It has to be done individually for each mechanisms that you wish to enable support for. 

```xml
<manifest ... >

    <!-- 
      This is needed to support Cydia Substrate -->
    <uses-permission android:name="cydia.permission.SUBSTRATE"/>

    <application ... >

        <!--
          This tells Cydia Substrate what class it should load -->
        <meta-data android:name="com.saurik.substrate.main" android:value="class.path.to.MyModuleClass"/>

        <!--
          This is needed to support Xposed Framework -->
        <meta-data android:value="true" android:name="xposedmodule" />
        <meta-data android:value="30+" android:name="xposedminversion" />
        <meta-data android:value="A Description" android:name="xposeddescription" />

    </application>

</manifest>
```

For `Cydia Substrate` the module class was defined in the above XML file. But for `Xposed Framework` we need to define this in a separate file `assets/xposed_init`. 

```
class.path.to.MyModuleClass
```

**The Module Initiation Class**

Above we just defined the path to the class that both `Xposed Framework` and `Cydia Substrate` should initiate during boot. Now we need to create the class. Both these injection mechanisms uses their own different structure, interface and classes. But `ReflectTools` comes with abstraction classes that work with both and at the same time adds additional features. 

```java
public class MyModuleClass extends MyModuleClass {

    /*
     * Small hack to get around Cydia's badly statically designed structure. 
     */
    public final static void initialize() throws Throwable {
        InitBridge.initialize( MyModuleClass.class );
    }

    @Override
    protected void onZygoteInit() {
        // Zygote has been started, Android is still not started, but we have root. 
    }
	
    @Override
    protected void onSystemInit(Context systemContext) {
        // Main Thread and System Context is ready
    }
	
    @Override
    protected void onProcessInit(Context context, String packageName, String processName) {
        // Package process has been created
    }
	
    @Override
    protected void onPackageInit(Context context, String packageName, String processName) {
        // Package has been launched
    }
}
```

**Adding Hooks**

Now that we have our initiator class, all we need is to add a hook to something. 

```java
@Override
protected void onProcessInit(Context context, String packageName, String processName) {
    if ("somePackage".equals(packageName)) {
        ReflectClass.fromName( packageName + ".MainActivity" ).bridge("someMethod", new MethodBridge(){
            @Override
            protected void bridgeBegin(BridgeParams params) {
                // Executed before the original
            }

            @Override
            protected void bridgeEnd(BridgeParams params) {
                // Executed after the original
            }
        });
    }
}
```

The above code will work regardless of whether the user has Xposed Framework or Cydia Substrate installed.

The only announce here, is that the `Cydia Substrate` people decided to use a static initiator method in a language that does not play well with static classes, hence the small hack in our `MyModuleClass` class. There is no way to statically locate child classes, which is why we need to manually parse it. It's only 3 additional lines of code, but it could have been avoided if `Cydia` had used interfaces like `Xposed`. 