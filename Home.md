# MaterialNavigationDrawer wiki
this is a simple wiki that show you all library functionality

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

for setting the pattern add in your init this code:
```java
setBackPattern(MaterialNavigationDrawer.BACKPATTERN_BACK_TO_FIRST);
```

if you have some pattern to suggest please comment on this [issue](https://github.com/neokree/MaterialNavigationDrawer/issues/33), thanks.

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

##### Can I add multi pane support to my navigation drawer? 
Yes, of course. <br>
multi pane support makes the drawer always open on the left, but only with tablet in landscape mode.<br>
for activate it, add this method to your <code>init()</code>
```java
addMultiPaneSupport();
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
##### My app do not require an account, how I can disable account information? 
You can simple use this method instead adding Accounts:
```java
this.replaceDrawerHeader(header);
```
where header is the bitmap or drawable used for the header of your drawer.