Setting up an Activity is a three step process:

1. [Create the activity class](#step-1-create-the-activity-class)
2. [Create the theme](#step-2-create-the-theme) 
3. [Connect all to the manifest](#step-3-connect-all-to-the-manifest) 

# Step 1: Create the activity class
Create a java class with your IDE, then make it extends <code>MaterialNavigationDrawer</code>
```java

public class MyNavigationDrawer extends MaterialNavigationDrawer {

    @Override
    public void init(Bundle savedInstanceState) {

    }
}
```
<code>MaterialNavigationDrawer</code> is an <code>ActionBarActivity</code>, but there are some important changes:

1. you have an [init](#init-method) method
2. you must not override <code>onCreate</code> method
3. you must not call <code>setContentView</code> method, because the library have it's own layout
2. you must not override <code>onBackPressed</code> method, because the library implement it on its own 

### init method
This method is called into the ActionBarActivity onCreate method.<br>
It is used for inserts the drawer list items (called [Sections](Sections)) and Accounts, if you are using the account drawer type. <br>
If you are doing a migration from another navigation drawer, you should put all activity customization here.<br>

**N.B. You must have at least one section added to the drawer or it is useless.**

# Step 2: Create the theme
Now that your activity class is created, you should choose what type of drawer you want.<br>
Open your styles.xml and add a new theme:
```xml
<style name="MyNavigationDrawerTheme" parent="MaterialNavigationDrawerTheme">
    <item name="colorPrimary">#8bc34a</item>
    <item name="colorPrimaryDark">#558b2f</item>
    <item name="colorAccent">#FFFFFF</item>
</style>
```
All themes should have <code>colorPrimary,colorPrimaryDark and colorAccent</code> item. They are added by AppCompat library for support all devices, from Froyo to Lollipop.

Like the official android themes, there are three types of the same theme:
- MaterialNavigationDrawer (Dark Navigation Drawer)
- MaterialNavigationDrawer.Light
- MaterialNavigationDrawer.Light.DarkActionBar

<!-- For advanced theme customization, please go there: [Advanced Theme Customization]() -->

# Step 3: Connect all to the manifest
The final step, you have to declare into your manifest the activity:
```xml
<activity android:name="MyNavigationDrawer" android:theme="@style/MyNavigationDrawerTheme" />
```

# Setup is complete!
Now you have a working navigation drawer.