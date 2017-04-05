On @MakeActivityStarter there is a field includeStartForResult used to make Activities generate startForResult and startWithFlagsForResult mothods. Example:

```
@MakeActivityStarter(includeStartForResult = true)
public class MainActivity extends Activity {}
```

we can start using:

```
MainActivityStarter.startForResult(activity, code)
```