Usage for Fragments are pretty the same as [Activities](Usage for Activities) with following differences:
 * In generated class, there is no method for Fragments start. Only newInstance, which is standard way to provide Fragment intent.
 * Arguments also need to be filled, but there is no onCreate method. In standard way it done on onCreateView, like in following code:

```java
public class TabbedPlaceholderFragment extends Fragment {

    @Arg int sectionNumber;

    public TabbedPlaceholderFragment() {}

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View rootView = inflater.inflate(R.layout.fragment_tabbed, container, false);
        ActivityStarter.fill(this);
        // ...
        return rootView;
    }
}
```

It also can be done in BaseFragment.