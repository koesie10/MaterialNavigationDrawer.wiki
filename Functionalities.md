### Learning Pattern
When the Activity starts, the drawer will be open automatically for let the users to know that there is a navigation drawer. It seems like pretty obvious to us, but there are some users that must be taught to do that (unfortunatelly).<br />

**Statically**, add this line in your navigation drawer theme: 
```xml
<!-- alpha, ufficially released from 1.3.3 -->
<item name="learningPattern">false</item>
```

**Programmatically**, add this code to your <code>init()</code> method:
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
**Statically**, add this line in your navigation drawer theme:
```xml
<item name="multipaneSupport">true</item>
```
**Programmatically**, add this method to your <code>init()</code>
```java
addMultiPaneSupport();
```
### Default Section Loaded
You can override the first section that is loaded when the navigation drawer starts.<br>
**Statically**, add this line in your navigation drawer theme:
```xml
<item name="defaultSectionLoaded">0</item>
<!-- 0 is default for the first, 1 for second etc. -->
```
**Programmatically**, add this method to your <code>init()</code>
```java
setDefaultSectionLoaded(0);
```

**NOTE** the section number starts from 0.

### Enable Action Bar Shadow / Toolbar Elevation
**Statically**, add this line in your navigation drawer theme:
```xml 
<item name="toolbarElevation">true</item>
```
**Programmatically**, add this method to your <code>init()</code>
```java
enableToolbarElevation();
```