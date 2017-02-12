@Optional annotation is used then we want to generate the variant of starter methods (start, getIntent, etc.) without one or more arguments. This arguments will be left with default values. This is simple example:

```java
public class MainActivity extends Activity {
    @Arg @Optional String name = "Marcin";
}
```

MainActivity defined this way can be both started this two ways:

```java
MainActivityStarter.start(context) // Field name will be left as "Marcin"
MainActivityStarter.start(context, "Maja") // Field name will be set to "Maja"
```

The same works with Fragments, Services and all other supported classes. Node that because of naming conflict, in this situation:

```java
public class MainActivity extends Activity {
    @Arg @Optional String name = "Marcin";
    @Arg @Optional String surname = "Moskala";
}
```

The possible usages will be only:

```java
MainActivityStarter.start(context)
MainActivityStarter.start(context, name)
MainActivityStarter.start(context, name, surname)
```