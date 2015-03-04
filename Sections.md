A section is a simple element of your navigation drawer list. 

<img src="https://raw.github.com/neokree/MaterialNavigationDrawer/master/art/section1.jpg" width="600px" />

With sections, you should structure your app, because every section should be an app functionality.

There are two type of section at this time: 
- Text Section
- Text and Icon Section

Every section could have a notifications number.<br>
Every section have a [target](#targets).

There are three different lists where you can add your section: 
- Top list (default list)
- Bottom List<br>
_It is a list used exclusively for About, Settings or other things like this._
- Account List<br>
_It is a list under the account list, used for addding accounts or other things._

**NOTE** If you add to the bottom list a section that doesn't mean that your section is pinned to the bottom.<br>
See [Material design guidelines](http://www.google.com/design/spec/patterns/navigation-drawer.html) > **Settings and support** for a complete explanation


# Adding a section to the drawer
For adding a section, you have to instantiate it in your init() method:
```java
MaterialSection section = newSection("Section 1", new FragmentIndex());
```
This is the simplest section you could use. <br>
For others, there is a complete list:
```java
// only text section, it opens an activity
public MaterialSection newSection(String title,Intent target)

// only text section, it opens a fragment
public MaterialSection newSection(String title,Fragment target)

// only text section, it calls target.onClick() method when section is clicked
public MaterialSection newSection(String title,MaterialSectionListener target)

// icon bitmap and text section, it opens an activity
public MaterialSection newSection(String title, Bitmap icon,Intent target)

// icon bitmap and text section, it opens a fragment
public MaterialSection newSection(String title, Bitmap icon,Fragment target)

// icon bitmap and text section, it calls target.onClick() method when section is clicked
public MaterialSection newSection(String title, Bitmap icon,MaterialSectionListener target)

// icon int resource and text section, it opens an activity
public MaterialSection newSection(String title, int icon,Intent target)

// icon int resource and text section, it opens a fragment
public MaterialSection newSection(String title, int icon,Fragment target)

// icon int resource and text section, it calls target.onClick() method when section is clicked
public MaterialSection newSection(String title, int icon,MaterialSectionListener target)

// icon drawable and text section, it opens an activity
public MaterialSection newSection(String title, Drawable icon, Intent target)

// icon drawable and text section, it opens a fragment
public MaterialSection newSection(String title, Drawable icon, Fragment target)

// icon drawable and text section, it calls target.onClick() method when section is clicked
public MaterialSection newSection(String title, Drawable icon, MaterialSectionListener target)
```

Then you have to add your section to the drawer list
```java
// add section to the top list
public void addSection(MaterialSection section)

// add section to the bottom list
public void addBottomSection(MaterialSection section)

// add section to the account list
public void addAccountSection(MaterialSection section)
```
**NOTE** that the first section you added is opened when the activity starts, so it **must** have a Fragment as target.

### Change Section Color
When a section that has a color is opened, the toolbar background color is setted to this value, and the status bar color is setted with the value of colorDark. <br>
If a section with color is clicked the text color (into the drawer) is colored with his color. If the section has an icon, the icon have the color of the section.

```java
mySection.setSectionColor(color,colorDark);
```
### Set/get number notifications
```java
int number = 4;
mySection.setNotifications(number);

int notifications = mySection.getNotifications();
```
# Targets
The target is what the drawer open when the section is clicked. 
There are three types of target:
- Fragment
- Intent
- Custom

### Fragment
Is the default target.<br>
When the section is clicked, the target fragment is replaced with the current one.

### Intent
When the section is clicked, the library calls the <code>startActivity()</code> with your intent. 

### Custom
When the section is clicked, the library calls your <code>MaterialSectionListener</code> onClick.

**NOTE:** after the click, this type of section remains hightlinked.<br>
You can override this behaviour calling the <code>section.unSelect()</code> in your listener.
