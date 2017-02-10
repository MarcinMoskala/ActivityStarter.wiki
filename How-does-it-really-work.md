Lot's of code generation examples are contained [here](/MarcinMoskala/ActivityStarter/tree/master/generationExamples), where they serve as a test cases (first code class and under that what is expected result from processor). 

Basically, processor is generations Starter class for each annotated Activity, Secvice etc. (or one with at least one annotated field). This Starter contains all methods, we use to start or get Intent for this class. It also always create fill method. This fill method is fund by ActivityStarter and it is started when we use ActivityStarter.fill(this). 

Here are few examples of code and what is generated from it. For:

```java
@MakeActivityStarter
public class MainActivity extends Activity {}
```

it will be generated:

```java
public final class MainActivityStarter {
  
  public static void fill(MainActivity activity) {
  }
  
  public static Intent getIntent(Context context) {
    Intent intent = new Intent(context, MainActivity.class);
    return intent;
  }
  
  public static void start(Context context) {
    Intent intent = getIntent(context);
    context.startActivity(intent);
  }
  
  public static void startWithFlags(Context context, int flags) {
    Intent intent = getIntent(context);
    intent.addFlags(flags);
    context.startActivity(intent);
  }
}
```

Activities are quite heavy because of 3 possible starters. 

For: 

```java
@MakeActivityStarter
public class SomeService extends Service {

    @Arg String name = "";

    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }
}
```

It will be generated:

```java
public final class SomeServiceStarter {
  public static void fill(SomeService service, Intent intent) {
    if(intent.hasExtra("nameStarterKey")) service.name = intent.getStringExtra("nameStarterKey");
  }

  public static Intent getIntent(Context context, String name) {
    Intent intent = new Intent(context, SomeService.class);
    intent.putExtra("nameStarterKey", name);
    return intent;
  }

  public static void start(Context context, String name) {
    Intent intent = getIntent(context, name);
    context.startService(intent);
  }
}
```

Node that there is still only one getIntent and start method. It is because argument is not optional. Here is example of result of optional arguments:

```java
public class MainFragment extends Fragment {
    @Arg @Optional String name;
    @Arg @Optional int id;
}
```

Will generate:

```java
public final class MainFragmentStarter {
  public static void fill(MainFragment fragment) {
    Bundle arguments = fragment.getArguments();
    if(arguments.containsKey("nameStarterKey")) fragment.name = arguments.getString("nameStarterKey");
    if(arguments.containsKey("idStarterKey")) fragment.id = arguments.getInt("idStarterKey", -1);
  }

  public static MainFragment newInstance(String name, int id) {
    MainFragment fragment = new MainFragment();
    Bundle args = new Bundle();
    args.putString("nameStarterKey", name);
    args.putInt("idStarterKey", id);
    fragment.setArguments(args);
    return fragment;
  }

  public static MainFragment newInstance(String name) {
    MainFragment fragment = new MainFragment();
    Bundle args = new Bundle();
    args.putString("nameStarterKey", name);
    fragment.setArguments(args);
    return fragment;
  }

  public static MainFragment newInstance(int id) {
    MainFragment fragment = new MainFragment();
    Bundle args = new Bundle();
    args.putInt("idStarterKey", id);
    fragment.setArguments(args);
    return fragment;
  }

  public static MainFragment newInstance() {
    MainFragment fragment = new MainFragment();
    return fragment;
  }
}
```