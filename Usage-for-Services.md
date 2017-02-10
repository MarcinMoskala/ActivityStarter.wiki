Usage for Services are pretty the same as [Activities](Usage for Activities) with following differences:
 * In generated class, there is no method for Service start. Only getIntent, which is standard way to provide Service intent.
 * Arguments also need to be filled, but there is no onCreate method. In standard way it is done in onStartCommand, like in following code:

```java
public class SomeService extends Service {

    @Arg String name;
    @Arg String surname;
    @Arg int id;

    public SomeService() {}

    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        ActivityStarter.fill(this, intent);
        Log.i("SomeService", name + " " + surname + " " + id);
        return super.onStartCommand(intent, flags, startId);
    }
}
```

It also can be done in BaseService.