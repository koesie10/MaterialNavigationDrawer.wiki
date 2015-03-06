This little tutorial shows how to move your current project to <code>MaterialNavigationDrawer</code>.

# 1. Prerequisites to know
- class <code>MaterialNavigationDrawer</code> is an <code>Activity</code>, because it extends <code>ActionBarActivity</code>
- All your current content will be a Fragment content

# 2. Move your content
Create two java classes:
- The navigation drawer class
- The first section class

Follow [this](Set up a Navigation Drawer Activity) guide for setting up the navigation drawer.
now move to the first section class and make it <code>extends Fragment</code>.
It's the time to move your content!
```java
public class MyOldContentActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.layout);

        Button button = this.findViewById(R.id.button);
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Log.i("Button","Button clicked");
            }
        });
    }
}
```
becomes...
```java
public class FragmentButton extends Fragment{

    @Override
    public View onCreateView(LayoutInflater inflater, @Nullable ViewGroup container, @Nullable Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.layout);
        
        Button button = view.findViewById(R.id.button);
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Log.i("Button","Button clicked");
            }
        });
        return view;

    }
}
```
**In short:** You need you copy and paste all your onCreate method to the fragment onCreateView method. 
Then inflate the layout with the <code>LayoutInflater</code> instead use <code>setContentView()</code> and call <code>findViewById</code> from the view inflated. 

Now after moving the layout resources, It's time for other things like menu items. 
Essentially you should copy and paste your old code into the Fragment or the Navigation Drawer activity. 
For doing that follow this simple rule: __The code I'm looking for needs to be global or it is related to a section view?__

For example if you move your <code>optionsMenu</code> methods into the Navigation Drawer activity class, this means that the menu is visible for all section app, but if it is related to a single section you need to move that code to the Fragment class. (and see [this question](http://stackoverflow.com/questions/8308695/android-options-menu-in-fragment) if you don't know how to have optionsMenu in Fragments)

# 3. Connect your fragment as first section
Now that all code has been moved, it's time to connect your drawer content. Go to your Navigation Drawer activity and create a new section that have your Fragment as a target (check the [Setup](Set up a Navigation Drawer Activity) if you don't remember how to do this)

# 4. Declare the activity
All activities should be declared in the Android Manifest, so open it and add the new Navigation Drawer activity.
```xml
<activity android:name=".MyNavigationDrawerActivity" android:theme="@style/NavigationDrawerTheme" />
```
**N.B.** remember that the theme must have a <code>MaterialNavigationDrawerTheme</code> has a parent!