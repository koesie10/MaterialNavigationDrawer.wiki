The drawer Header determines the type of your drawer. 

At this time, this library implements these types:
- Accounts
- Image
- No Header
- Custom

# Accounts
Like the mosts google like apps, it shows the account informations.<br>
This is the default drawer type, visit the [Account section](https://github.com/neokree/MaterialNavigationDrawer/wiki#account) for other information.

# Image
It shows a simple image in 16:9 <br>
To enable it, add this line to your custom Theme in your <code>styles.xml</code>:
```xml
<item name="drawerType">@integer/DRAWERTYPE_IMAGE</item>
```
Then you can set your image in your Activity using this code in your <code>init()</code> method:
```java
this.setDrawerHeaderImage(this.getResources().getDrawable(YOUR_DRAWABLE));
```
# No Header
Simple removes the header from the drawer.<br>
To enable it, add this line to your custom Theme in your <code>styles.xml</code>:
```xml
<item name="drawerType">@integer/DRAWERTYPE_NO_HEADER</item>
```
# Custom Header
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