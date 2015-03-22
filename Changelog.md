### 1.3.3 
- added 'enable action bar shadow' functionality
- resolved issue [#230](https://github.com/neokree/MaterialNavigationDrawer/issues/230)
- added 'Default section loaded' functionality
- fixed issue [#200](https://github.com/neokree/MaterialNavigationDrawer/issues/200)
- fixed issue [#187](https://github.com/neokree/MaterialNavigationDrawer/issues/187)
- added method <code>removeSection</code> for removing sections at runtime

### 1.3.2
- updated material-ripple library
- resolved issue [#157](https://github.com/neokree/MaterialNavigationDrawer/issues/157)
- resolved back to pattern issue with toolbar [#181](https://github.com/neokree/MaterialNavigationDrawer/issues/181)
- resolved issue [#157](https://github.com/neokree/MaterialNavigationDrawer/issues/157)
- added method <code>removeAccount</code>, now accounts can be removed programmatically.
- added method <code>isDrawerOpen</code> for checking if drawer is open or close

### 1.3.1
- changed ripple effect library to [material-ripple](https://github.com/balysv/material-ripple)
- account type -> created methods for set programmatically the username and email text color.
- fixed more than 3 tabs bug [#149](https://github.com/neokree/MaterialNavigationDrawer/issues/149)
- fixed smallestScreenWidthDp bug [#145](https://github.com/neokree/MaterialNavigationDrawer/issues/145)
- fixed background clickable bug [#146](https://github.com/neokree/MaterialNavigationDrawer/issues/146)
- fixed [#143](https://github.com/neokree/MaterialNavigationDrawer/issues/143) bug
- fixed [#140](https://github.com/neokree/MaterialNavigationDrawer/issues/140) bug
- now section can use his real color using <code>newSectionWithRealColor</code> methods
- fixed section click behaviour [#91](https://github.com/neokree/MaterialNavigationDrawer/issues/91) 
- fixed layout problems [#137](https://github.com/neokree/MaterialNavigationDrawer/issues/137)
- sections are now clickable if drawer is not closed properly [#120](https://github.com/neokree/MaterialNavigationDrawer/issues/120)

### 1.3
- added multiple profile support
- added account section list
- fixed bug at #33 issue
- hiding menu when the drawer is open (testing)
- added RTL support
- added master/detail flow
- added drawer dark theme on -> MaterialNavigationDrawerTheme
- fixed OutOfMemory errors

### 1.2.9
- Added backpattern custom
- resolved multipanes problems
- removed default ripple support to all devices, added possibility to set to all 14+ devices.
- added text notifications on sections
- fixed change to first section on device rotation
- added DrawerListener callbacks
- fixed multiple clicks on drawer closing
- added drawer header types

### 1.2.8
- added support for int resources in <code>newSection</code> methods
- changed method name from <code>addSuheader</code> to <code>addSubheader</code>
- added support to API 10 (Gingerbread)
- added ripple effect on every device with API 14+, thanks to [Android-UI library](https://github.com/markushi/android-ui)
- added learning pattern, now as default drawer will be open on starts.
- added back pattern.


### 1.2.7
- added Roboto font instead default internal font, thanks to [Calligraphy library](https://github.com/chrisjenx/Calligraphy)
- added subheaders support.
- added method for remove account data section from drawer.
- section now support custom listeners.

### 1.2.6
- added multi pane support
- removed arrow animation when drawer is open/close
- bottomSections now is not pinned to the bottom following material design guidelines
- fixed account image background height problem

### 1.2.5
- fixed tablet width drawer bug
- added fade effect when switching between accounts for background image

### 1.2.4
- added Google Gmail app transitions when switching accounts.

### 1.2.1
- fixed return null on init() [issue](https://github.com/neokree/MaterialNavigationDrawer/issues/24)
- added DarkActionBar theme
- fixed fragments overlapping [issue](https://github.com/neokree/MaterialNavigationDrawer/issues/23)
- now is possible change actionbar title from fragment

### 1.2
- fixed addSection bug found [here](https://github.com/neokree/MaterialNavigationDrawer/issues/21)
- now there are Dark (default) and Light version of <code>MaterialNavigationDrawerTheme</code>
- removed useless <code>newBottomSection()</code>, use <code>newSection()</code> instead
- added <code>getAccountAtCurrentPosition(int position)</code> that get the current account at position passed.

#### 1.1.9
- navigation drawer under status bar and status bar colors

#### 1.1.8
- Async load for account informations

#### 1.1.7
- Added Multiple Account support with max of 3. 

#### 1.1.3
- Added both Fragment support ( Google support Fragment and Android Fragment)

#### 1.1
- Added notification functionality
- passing to android.app.Fragment from support Fragment
- Added secondAccount and thirdAccount functionality

#### 1.0.1
- Added to maven central repository

#### 1.0
- Create base Navigation Drawer with material design style and Sections