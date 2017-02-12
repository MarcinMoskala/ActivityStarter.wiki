This, simple Activity:

```java
public class MainActivity extends BaseActivity {

    @Arg String name;
    @Arg int id;
    @Arg char grade;
    @Arg boolean passing;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }
```

supposing, that we inclide in BaseActivity: (one for all classes)

```java
public class BaseActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        ActivityStarter.fill(this, savedInstanceState);
    }

    @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        ActivityStarter.save(this, outState);
    }
}
```

is in fact equivalent of:

```java
public class MainActivity extends BaseActivity {

    private static String NAME_KEY = "nameArg";
    private static String ID_KEY = "idArg";
    private static String GRADE_KEY = "gradeArg";
    private static String PASSING_KEY = "passingArg";

    public static void start(Context context, String name, int id, char grade, boolean passing) {
        Intent intent = new Intent(context, MainActivity.class);
        intent.putExtra(NAME_KEY, name);
        intent.putExtra(ID_KEY, id);
        intent.putExtra(GRADE_KEY, grade);
        intent.putExtra(PASSING_KEY, passing);
        context.startActivity(intent);
    }

    String name;
    int id;
    char grade;
    boolean passing;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        if(savedInstanceState == null) {
            Intent intent = getIntent();
            name = intent.getStringExtra(NAME_KEY);
            id = intent.getIntExtra(ID_KEY, -1);
            grade = intent.getCharExtra(GRADE_KEY, 'a');
            passing = intent.getBooleanExtra(PASSING_KEY, false);
        } else {
            name = savedInstanceState.getString(NAME_KEY);
            id = savedInstanceState.getInt(ID_KEY, -1);
            grade = savedInstanceState.getChar(GRADE_KEY, 'a');
            passing = savedInstanceState.getBoolean(PASSING_KEY, false);
        }
    }

    @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putString(NAME_KEY, name);
        outState.putInt(ID_KEY, id);
        outState.putChar(GRADE_KEY, grade);
        outState.putBoolean(PASSING_KEY, passing);
    }
}
```