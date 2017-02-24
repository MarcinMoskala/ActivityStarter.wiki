In ActivityStarter argument keys can be specyfied for each argument. To do it, there must be key value provided in annotation:

```kotlin
public class MainActivity extends Activity {
    @Arg(key = "SOME_NAME") String name;
}
```