# MaterialNavigationDrawer wiki
**This wiki refers to the old 1.2.9 version.<br> For the newest 1.3 please be patient, I'm working to create the documentation.<br> If you don't know how to do something, you could send me a mail**

### Drawer Type
It determines the type of the drawer.<br>
At this time, this library implements these types:
- Accounts
- Image
- No Header
- Custom

###### Accounts
Like the mosts google like apps, it shows the account information.<br>
This is the default drawer type, visit the [Account section](https://github.com/neokree/MaterialNavigationDrawer/wiki#account) for other information.
###### Image
It shows a simple image in 16:9 <br>
To enable it, add this line to your custom Theme in your <code>styles.xml</code>:
```xml
<item name="drawerType">@integer/DRAWERTYPE_IMAGE</item>
```
Then you can set your image in your Activity using this code in your <code>init()</code> method:
```java
this.setDrawerHeaderImage(this.getResources().getDrawable(YOUR_DRAWABLE));
```
###### No Header
Simple removes the header from the drawer.<br>
To enable it, add this line to your custom Theme in your <code>styles.xml</code>:
```xml
<item name="drawerType">@integer/DRAWERTYPE_NO_HEADER</item>
```
###### Custom Header
replace the 16:9 header space in your drawer with a custom view.<br>
To enable it, add this line to your custom Theme in your <code>styles.xml</code>:
```xml
<item name="drawerType">@integer/DRAWERTYPE_CUSTOM</item>
```
Then you can set your view in your Activity using this code in your <code>init()</code> method:
```java
View view = LayoutInflater.from(this).inflate(R.layout.custom_drawer,null);
setDrawerHeaderCustom(view);
```
### Sections
A section is a simple element of your navigation drawer list. 
There are two type of section at this time: 
- Text Section
- Text and Icon Section

Every section could have a notifications number.

There are two different lists where you can add your section: 
- Top list (default list)
- Bottom List<br>
_It is a list used exclusively for About, Settings or other things like this._

**NOTE** If you add to the bottom list a section that doesn't mean that your section is pinned to the bottom.<br>
See [Material design guidelines](http://www.google.com/design/spec/patterns/navigation-drawer.html) > **Settings and support** for a complete explanation
###### Create Section methods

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
###### Add Section Methods
```java
// add section to the top list
public void addSection(MaterialSection section)

// add section to the bottom list
public void addBottomSection(MaterialSection section)
```
**NOTE** that the first section you added is opened when the activity starts, so it **must** have a Fragment as target.

###### Change Section Color
When a section that has a color is opened, the toolbar background color is setted to this value, and the status bar color is setted with the value of colorDark. <br>
If a section with color is clicked the text color (into the drawer) is colored with his color. If the section has an icon, the icon have the color of the section.

```java
mySection.setSectionColor(color,colorDark);
```
###### Set/get number notifications
```java
int number = 4;
mySection.setNotifications(number);

int notifications = mySection.getNotifications();
```
### Subheaders
###### Add subheader method
```java
@Override
    public void init(Bundle savedInstanceState) {
        this.addSubheader("Subheader title");
    }
```

### Separators
A separator (or divisor) is a simple grey line used for diversify group of sections.

###### Add separator method
```java
@Override
    public void init(Bundle savedInstanceState) {
        this.addDivisor();
    }
```
### Account
A collection of user data.<br>
This library not implements an Android Account, it allows only to set user data in your navigation drawer.<br>
**NB** At this time you can add accounts until a max number of 3 accounts.

###### Create Accounts methods
```java
public MaterialAccount(String title, String subTitle, Drawable photo,Bitmap background)

public MaterialAccount(String title, String subTitle, Drawable photo,Drawable background)

public MaterialAccount(String title, String subTitle, Bitmap photo, Drawable background)

public MaterialAccount(String title, String subTitle, Bitmap photo, Bitmap background)
```

###### Add to your navigation drawer
```java
MaterialAccount account;
this.addAccount(account);
```
###### Update the accounts informations asyncronously
```java
// change the account information
account1.setTitle("example");
// update the drawer views information
notifyAccountDataChanged();
```

###### Know when your account is clicked / when it change
implements <code>MaterialAccountListener</code> in your <code>MaterialNavigationDrawer</code>
and then connect your listener to the navigation drawer
```java
// set listener
this.setAccountListener(this);
```
### Learning Pattern
When the Activity starts, the drawer will be open automatically for let the users to know that there is a navigation drawer. It seems like pretty obvious to us, but there are some users that must be taught to do that (unfortunatelly).

if you want to disable it, add this code to your <code>init()</code> method:
```java
this.disableLearningPattern();
```
### Back Pattern
There are a lot of methods for use the back button. 
Actually this library supports these patterns:
- Back Anywhere (default) <br>_(if user click on back button, the activity will close)_
- Back to first <br>_(if user click on back button, the content change to the first section fragment)_
- Custom backpattern <br>_(see below)_

for setting the pattern add in your init this code:
```java
setBackPattern(MaterialNavigationDrawer.BACKPATTERN_BACK_TO_FIRST);
```
###### BACKPATTERN_CUSTOM:
When you use this backpattern you should override this method in your <code>MaterialNavigationDrawer</code> Activity:
```java
@Override
    protected MaterialSection backToSection(MaterialSection currentSection) {
        // example of use:
        if(currentSection == night) {
            return last;
        }

        if(currentSection == last) {
            return section1;
        }
        return super.backToSection(currentSection);
    }
```
if you have some pattern to suggest please comment on this [issue](https://github.com/neokree/MaterialNavigationDrawer/issues/33), thanks.

### Multipane
multi pane support makes the drawer always open on the left, but only with tablet in landscape mode.<br>
for activate it, add this method to your <code>init()</code>
```java
addMultiPaneSupport();
```

### FAQ

##### How can I get my action bar / toolbar?

From your Activity:
```java
// get toolbar
this.getToolbar();
// get Action Bar
this.getSupportActionBar();
```
From your Fragment:
```java
// get toolbar
((MaterialNavigationDrawer)this.getActivity()).getToolbar();
// get action bar
this.getActivity().getSupportActionBar();
```

##### How can I get the current Section?

From your Activity:
```java
this.getCurrentSection();
```
From your Fragment:
```java
((MaterialNavigationDrawer)this.getActivity()).getCurrentSection();
```
##### How can I set user background/user photo asynchronously?
When your image is loaded from the web, in your async Thread change your account information like this:
```java
// set photo
account.setPhoto(photo);
// set background
account.setBackground(background);
```
And then call the <code>notifyAccountDataChanged</code> method on ui thread:
```java
runOnUiThread(new Runnable() {
        @Override
        public void run() {
            notifyAccountDataChanged();
        }
    });
```
##### How can I get the current Account?

From your Activity:
```java
this.getCurrentAccount();
```
From your Fragment:
```java
((MaterialNavigationDrawer)this.getActivity()).getCurrentAccount();
```

##### How can I get an account knowing his current position?

From your Activity:
```java
int position;
this.getAccountAtCurrentPosition(position);
```
From your Fragment:
```java
((MaterialNavigationDrawer)this.getActivity()).getAccountAtCurrentPosition(position);
```

##### How enable the toolbar arrow effect?
for default, it is disabled.
If you want to re-enable it add this to your <code>init()</code> method:
```java
allowArrowAnimation();
```

##### How can I takes the toolbar color when a section with color is clicked? 
Well, if you want to follow exactly the material design guidelines you have not to do it. 
If you want to mock this functionality, on your extended Fragment class insert this code:
```java
@Override
    public void onResume() {
        super.onResume();
        ((MaterialNavigationDrawer)this.getActivity()).changeToolbarColor(primaryColor,primaryColorDark);
    }
```

##### How enable the ripple support on lower devices? 
Ripple support activate the ripple when a section is clicked/tapped. 
As default is enabled on Lollipop devices and on Kitkat devices if Theme use a <code>TranslucentKitKatStatusBar</code> Theme
To enable it on all 14+ devices, add this line to your custom theme:
```xml
<item name="rippleBackport">true</item>
```

##### I want to set other value than numbers as notification
You could set a Text as your notification using:
```java
section.setNotificationsText("MyValue");
```