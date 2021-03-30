# **Rotating picture display**
## Display pictures that reside on your computer disk and network disks
### Source code location: [https://github.com/avifarah/Rotate.Pictures](https://github.com/avifarah/Rotate.Pictures)
#### Original writeup in: [https://www.codeproject.com/Articles/1204207/Rotating-Picture-Display](https://www.codeproject.com/Articles/1204207/Rotating-Picture-Display)

## Introduction

The purpose of this solution is to display pictures in a random fashion, similar to some picture display apparatuses appearing mostly around the holidays.  ![Figure 1](https://github.com/avifarah/Rotate.Pictures/blob/master/images/PhysicalPictureDisplay.jpg)  For this purpose the system will retrieve still and motion pictures in directories and subdirectories to display them, continuously, in a random order.

### Description of the interface

![Figure 2](https://github.com/avifarah/Rotate.Pictures/blob/master/images/ApplicationExample.png)
[_Figure 2.  A snapshot of the program_]

The display is composed of:

* Menu, see top left of _Figure 2_ (menu has **Tools** and **Stretch mode...**)
* Picture, occupying the majority of the display real estate of the window
* Bottom bar, aka status bar, appearing mostly in yellow background, containing both information and actions controls

The Menu items allow you to change most the factors provided in the configuration file, discussed below.

The picture is “clickable”, meaning, mouse selection of the picture toggles the rotate/hold-still mode of the picture rotation, alternatively the keyboard space bar will toggle between rotate/hold-still mode of rotation.  The rotation mode has a visual indicator represented by a a traffic-light circle, in the bottom "status" bar.  Green for rotating automatically mode ![Figure 3](https://github.com/avifarah/Rotate.Pictures/blob/master/images/RotatingMode.png) [_Figure 3_] and Red for holding-still mode ![Figure 4](https://github.com/avifarah/Rotate.Pictures/blob/master/images/StillMode.png) [_Figure 4_].  The green/red traffic-light indicator is “clickable” as well and has the same effect as selecting the picture with the mouse or pressing the space bar of the keyboard.  Another subtle visual effect of rotate vs hold-still is that the progress bar is displayed when the pictures are in rotate mode, while the progress bar disapears when the mode is hold-still mode.

The bottom bar allows you to move back and forth through the pictures.  You may move forward, in a random selection, without waiting for the internal timer to rotate the pictures forward, by selecting on the right keyboard arrow or select the right arrow control, at the bottom right of the display.
 You may move backwards, through the history of pictures displayed, by pressing on the left arrow key of the keyboard or by selecting the left arrow control, at the bottom left of the screen.

The bottom bar, to the right of the left arrow control, contains the full path of the picture displayed ![Figure 5](https://github.com/avifarah/Rotate.Pictures/blob/master/images/PicturePath.png).  This path can be selected and copied, though not modified, nor will you be able to enter a path of a valid picture to be displayed.

While the program loads pictures you will see the directory path of the currently loading directory after a label: "Retreiving". ![Figure 6](https://github.com/avifarah/Rotate.Pictures/blob/master/images/DisplayFolderLoading.jpg)  This area including the "Retieving" label and the area holding the directory-path-being-loaded will disapear after all pictures are loaded.

Next on the bottom bar is a progress bar that displays the time progress to moving on to the next picture.  The progress bar will disapear if the mode for rotation is set to stand-still.

The red-circle-with-a-backslash-line-through-it-on-a-white-background button, to the right of the progress bar and the third icon left from the right arrow control, in _Figure 3_ and in _Figure 4_, allows you to select the current picture not to be displayed any longer.  This action will not physically delete the picture from the disk, it will only avoid displaying it.

## Installation

Installation itself is copy-paste installation.  If you prefer to compile the source then get the code compile it in **Release** mode then either set a screen shortcut, a start menu shortcut or both to the **Rotate.Pictures.exe** in that **Release** directory.  Alternatively, copy the **Release** directory to a different location and set your shortcut(s) there.  In which case you will modify the app.config as per next section.

Alternatively, you will not compile the code, you will copy the code from the **Releases** tab part of **Tags**.  Getting there: from the **github** site: [https://github.com/avifarah/Rotate.Pictures](https://github.com/avifarah/Rotate.Pictures), the left most tab **Code** which is red underlined in the depiction below, select the **tag** on the sub-menu: ![Figure 7](https://github.com/avifarah/Rotate.Pictures/blob/master/images/LatestRelease.jpg)  then select the **Releases** tab as in the depiction below: ![Figure 8 Releases](https://github.com/avifarah/Rotate.Pictures/blob/master/images/Releases.jpg)

A second way to reach latest compiled code: select the **Latest** (encircled hyperlink) in the very right hand side of the **code** tab under **Releases** heading, in order to just copy the latest released program.  (Since Github offers two paths to do this operation, I decided to present both paths.)

Now extract all files (except for 2 **Source code** files) from the latest release into a directory of your choice.  For example extract the files into **`c:\Rotate.Pictures`** or **`c:\Program Files\Rotate.Pictures`**.  For your convenience, set shortcuts for the **Rotate.Pictures.exe** in either the taskbar and/or start-menu.  In this case you will modify the **Rotate.Pictures.exe.config** as per next section.

## Setting a shortcut

The easiest way to set a shortcut to an executable (a .exe file) in the home screen, right click on the background picture in the home screen of windows in the dropdown window and select **New**, then select **Shortcut** in the secondary menu that is displayed.  At this point follow the screens and instructurtions to create a shortcut.  ![Figure 9](https://github.com/avifarah/Rotate.Pictures/blob/master/images/ScreenShortcut.PNG)

## Preparing for Running

Modify the App.config file before you compile your code (or Rotate.Pictures.exe.config file, if you copied the release files) to make the configuration changes prior to running the application the first time.  Thereafter, you may modify the configuration values from within the running application.  

App.config (or Rotate.Pictures.exe.Config) is divided into sections.  The sections that you are interested in for modification are: `appSettings` and `log4net`.  Modify the **value** entries in the appSettings section as per the comments in the section.

I recommend that you modify the **value** entry of three (3) entries of the **appSettings** section as in _listing 1_ and one (1) **value** entry of the type **log4net.Util.PatternString** in the **log4net** section.

### appSetting section

1. Modify the **value** entry of **Initial Folders**, enter the directory from where you wish pictures to be extracted.  The program extract pictures from these directory(ies) and all of their subdirectories.  If you have more than one root directory then separate those root directories with a semicolon.  
1. Modify the **value** entry of **First picture to display**, there are a few places, like the very beginning before pictures are read where this **First picture to display** is an important filler.  
1. Modify the **value** of entry **FilePath to save Pictures to avoid** to the location of the file where you wish to store all pictures that you wish not to be displayed but do not wish to delete them from you picture collection. 

The app.config (or Rotate.Pictures.exe.Config), are an XML formatted file.  If you are not familiar with XML formatting, then what you need to know is:

1. _A comment is surrounded with `<!--` and `-->`._
1. _A section is delimited by a name in angled brackets, so for example:  `<appSettings> ... </appSettings>` or `<log4net> ... </log4net>`._
1. _In the **appSettings** section each entry is of the form `<add key="key-name" value="key-value" />`._

```XML
<appSettings>
  <!-- Directories where the system will look for pictures to display.
       Directories are semicolon separated.  Ex: value="g:\pic;m:\pic" -->
  <add key="Initial Folders" value="C:\Pictures" />

  <!-- Depth of stack keeping the displayed pictures, meaning you may go
       back-up up to "Max picture tracker depth" of displayed pictures -->
  <add key="Max picture tracker depth" value="1000" />

  <!-- These are the only extensions that the system will consider.
       Extensions are semicolon separated.
       Extensions must start with a period (".").  -->
  <add key="Still pictures" value=".jpg;.bmp;.gif;.png;.psd;.tif" />
  <add key="Motion pictures" value=".mov;.avi;.mpg;.mp4;.wmv;.3gp" />

  <!-- Image stretch may be:
       "Fill"        -  Stretch the picture height and width independently
                        to fill the display window.
       "None"        -  Original size of height and width is maintained.
                        No stretching is done.
       "Uniform"     -  Stretches the height and width uniformly until the
                        one of the directions equals the height or the width
                        of the window
       "UniformToFill"	Stretches the height and width uniformly passed the
                        the first direction reaching the window's height or
                        width and until the second dimension reaches the
                        height or width of the window -->
  <add key="Image stretch" value="Uniform" />

  <!-- Time to wait between display of one picture to the next.
       Value may contain fraction of a second.  -->
  <add key="Timespan between pictures [Seconds]" value="15" />

  <!-- The first picture to be displayed is treated differently than the rest of
       the pictures.  However, if you leave the value of "First picture to display"
       blank then the system will treat the first picture like it treats the rest
       of the picture, choose it randomly.  Though not having first picture may 
       mean that your wait for "Timespan between pictures [Seconds]" before the 
       first picture appears. -->
  <add key="First picture to display" value="C:\Pictures\Ben\IMG_0840-1.JPG" />

  <!-- The system will start with automatic rotation of picture if the value to 
       "On start image rotating" is true otherwise the first picture will be
       frozen until you change the running status by selecting (click) on the
       picture or select the forward arrow  -->
  <add key="On start image rotating" value="True" />

  <!-- I recommend not playing with this "Visual heartbeat" value.  This value 
       given in milliseconds determines how often the system will check for a
       display update.  For example the progress bar depends on this heart-beat.
  -->
  <add key="Visual heartbeat" value="400" />

  <!-- Fast forward in seconds when the "fast forward" button is selected during
       the display of a motion picture -->
  <add key="Fast Forward [Seconds]" value="10" />

  <!-- If key "Pictures Indices To Avoid.  Comma separated" exists then pictures 
       to avoid will be stored here, in the value field.  
       If key "FilePath to save Pictures to avoid" exists and its value is a valid 
       file then pictures to avoid will be stored here.  Therefore, it is possible 
       to have one places to save the Do-not-save information, two places to save 
       the information or none.  "FilePath to save Pictures to avoid" may be given
       as a relative path to the running program or full path.                 -->
  <add key="Pictures Indices To Avoid.  Comma separated" value=""/>
  <add key="FilePath to save Pictures to avoid" value="Rotate.Picture.lst"/>

  <!-- A placeholder to remember the last volume setting, 
       even between invocation of the program.  Value should be in
       a range of 0.0 - 1.0 -->
  <add key="MediaVolume" value="0"/>
</appSettings>
```

[_Listing 1_]

Most all of the entries in the appSettings section of the configuration file in _Listing 1_ above, can be done from within the running program.

### log4net section

Unlike changes to the previous section **appSettings**, changes to this next section, **log4net** (see _Listing 2_ below), cannot be performed except in the configuration file.

This, second section of interest--**log4net**, instructs the program to automatically generate an empty log file and in case of an error, the error message will be saved in that file (and the file will no longer be empty).  This log file, by default, will reside in your %temp% directory.  (If you are not familiar with this, %temp%, notation then open your file browser and enter **%temp%** in the address bar to discover your %temp% directory.)

If you prefer not to record errors then erase the default entry of: `${temp}\Logs\RotatePictures\RotatePictures.%date{yyyyMMdd}.log` and set the **value** of the **log4net.Util.PatternString** file type to: `<file type="log4net.Util.PatternString" value="" />`, or else enter another file path.  (See _Listing 2_ below).

**I expect the file to be empty most of the time.  The log4net library will remove old files during successive runs, therefore, your disk will not incure a noticable storage leak.**

```XML
<log4net>
  <appender name="Console" type="log4net.Appender.ConsoleAppender">
    <layout type="log4net.Layout.PatternLayout">
      <conversionPattern value="%5level - %message%newline" />
    </layout>
  </appender>
  <appender name="AppRollingFile" type="log4net.Appender.RollingFileAppender">
    <!-- Set the value to the directory where you care for messages to go into.
         The %date{yyyyMMdd} translates to the date value, 4 digit year,
         2 digit month and 2 digit day.  Date value when the program started
         executing -->
    <file type="log4net.Util.PatternString" value="${temp}\Logs\RotatePictures\RotatePictures.%date{yyyyMMdd}.log" />
    <lockingModel type="log4net.Appender.FileAppender+MinimalLock" />
    <appendToFile value="true" />
    <rollingStyle value="Composite" />
    <maximumFileSize value="3MB" />
    <maxSizeRollBackups value="15" />
    <layout type="log4net.Layout.PatternLayout">
      <conversionPattern value="%-5level [%thread] (%file:%line) [%d{yyyy-MM-dd HH:mm:ss.fff}] %message%newline" />
    </layout>
  </appender>
  <root>
    <level value="ALL" />
    <appender-ref ref="Console" />
    <appender-ref ref="AppRollingFile" />
  </root>
</log4net>
```

[_Listing 2_]

### Errors

Obviously, if there was an error, I will appreciate it if you let me know about the error by entering an **issue** in the **Issues** section of the repository.  Please enter as many details as you can, including the content of the log file. ![Figure 10](https://github.com/avifarah/Rotate.Pictures/blob/master/images/NewIssue-2.png)

## Running the program

After you start running the program you may change most of the meta data values, the ones we saw in the **appSettings** section of the configuration file, through the two menu items: **Tools** and **Stretch Mode…**.
![Figure 11](https://github.com/avifarah/Rotate.Pictures/blob/master/images/TopMenuItems.png)

### **Stretch Mode…** menu item

We will start with the second menu item.  Selecting **Stretch Mode...** menu item will yield:
![Figure 12](https://github.com/avifarah/Rotate.Pictures/blob/master/images/StretchMode.png)
[_Figure 12_]

The picture displayed in _Figure 2_ is in the **Uniform** stretch mode.

**Comment:** The dialog, displayed in _Figure 12_, does not have taskbar but you may drag it by selecting, holding and dragging any background area.
Setting an option in the **Stretch Mode..."** dialog is equivalent to selecting one of the configuration setting options in _Listing 3_ and change the value of the **key="Image stretch"** in _Listing 1_.

```XML
<add key="Image stretch" value="Fill"/>
<add key="Image stretch" value="None"/>
<add key="Image stretch" value="Uniform"/>
<add key="Image stretch" value="Uniform ToFill"/>
```

[_Listing 3_]

### Stretch Modes details

1. **Uniform** stretch mode means that the picture will grow/shrink in the same proportions in both horizontal and vertical directions as the window expands and shrinks.  This mode will stretch the picture until one of the axes, either horizontal or vertical directions, reaches the windows display measure.  This stretch mode necessitates that either the picture fits exactly in the display window or some background will not be covered by the picture.
1. **Fill**, will stretch the picture differently in the horizontal and vertical directions so the picture fills the entire window, even as you stretch and contract the window.
1. **None** will not stretch the picture even as you stretch the window.
1. **Uniform ToFill** will stretch the picture proportionally, past the point where the first axis reaches the measure of the window and until the second axis reaches the measure of the display window.  This streatch mode, necessitates that either the picture fits exactly in the display window of part of the picture will be hidden.

## The Tools menu dropdown

![Figure 13](https://github.com/avifarah/Rotate.Pictures/blob/master/images/ToolsMenu.png)

The Tools set of menus options, control most of the rest of the options in the configuration.  Following, we will go through the **Tools** menu drop down one menu-item by one.

### Time between pictures…

![Figure 14](https://github.com/avifarah/Rotate.Pictures/blob/master/images/TimeBetweenPictures.png)

**Comment:** The dialog does not have taskbar but you may drag it by selecting, holding and dragging any background area.

This dialog will allow you to control the time, in seconds, between pictures.  The dialog will not accept numbers that are not positive.  (It will accept neither 0 nor negative numbers nor text.)

This option is equivalent to configuration option:

```XML
<add key="Timespan between pictures [Seconds]" value="15"/>
```

in the configuration file (_Listing 1_ above).  Setting the value in the configuration file to a non-number, 0 or a negative number, will not take effect and the program will reset the value to **10 seconds** between pictures.  Though, for the most part, the view will not allow you to enter alpha characters nor a negative number.

### Pictures meta data…

![Figure 15](https://github.com/avifarah/Rotate.Pictures/blob/master/images/PictureMetaDataDetails.png)

**Comment:** Since this menu option allows for changes in the loaded picture folder(s) this option will not be available while the program loads the picture collection information.  Therefore, in the beginning and depending on the number of pictures that you have for the program to know about, the **Picture meta data…** option will be greyed out.

**Comment:**    While pictures are being loaded the taskbar will display the folder that is being loaded (to the right of the label **Retrieving:**) ![Figure 16](https://github.com/avifarah/Rotate.Pictures/blob/master/images/DisplayFolderLoading.jpg)  The **Retrieving** label as well as the area displaying the folders being loaded will disapear once all pictures are loaded.

**Comment:** The **Picture meta data details** dialog does not have taskbar but you may drag it by selecting, holding and dragging any background area.

#### Items within the dialog

**Picture Foler(s):** 	 is the folder from which pictures will be extracted.  If you have multiple such "root" directories, then separate them with a semicolon (";").  Notice that pictures in subdirectories of the "root" directory will be extracted automatically.  Setting this item is equivalent to setting the value of the configuration key “Initial Folders”:

```XML
<add key="Initial Folders" value="M:\Pictures" />
```

See _Listing 1_ above.  At this point the program will freeze the rotation of the pictures for a while and reload the listing of the pictures.

**First picture to display:** The most prominent function of the first picture is displaying the first picture when you start the application before pictures were read in.  Without it the very first picture will be blank as the display comes up before the background process starts in reading the pictures.  The second function of the first picture is the icon of the main window (not the icon of the application) is set to the first picture.  First picture need not be part of the pictures in the directory structure under the root directory(ies).  Setting this item is equivalent to setting the value of the configuration key “First picture to display”:

```XML
<add key="First picture to display" value="M:\Pictures\Ben\IMG_0840-1.JPG" />
```

**Still pictures extensions:** This item defines the kind of picture files that will be extracted from the root directory(ies) and their subdirectories.  File suffixes that do not appear here (or in the **Motion pictures extensions:** will be ignored).  This item is equivalent to setting the value of the configuration key “Still pictures”

```XML
<add key="Still pictures" value=".jpg;.bmp;.gif;.png;.psd;.tif" />
```

At the end of the line you see a button labeled “**R**”.  “**R**” will restore the value to their original value: ".jpg;.bmp;.gif;.png;.psd;.tif"

**Motion pictures extensions:**	This item defines the kind of motion picture files that will be extracted from the root directory(ies) and their subdirectories.  File suffixes that do not appear here (or in the **Still pictures extensions:**) will be ignored.  This item is equivalent to resetting the value of configuration key "Motion pictures":

```XML
<add key="Motion pictures" value=".mov;.avi;.mpg;.mp4;.wmv;.3gp" />
```

The “R” button at the end of the line will restore original value: ".mov;.avi;.mpg;.mp4;.wmv;.3gp"

**Comment:** When selecting the OK button of the **Pictures meta data details** dialog you will:

* Reload all pictures in the Picture(s) folder textbox.  Even if no change happened!
* Reset historic picture buffer to empty
* Set the do-not-display picture set to empty.  If you wish to preserve the do-not-display pictures, then you should first select the _Manage no-display pictures-list…_ menu item and save the list to a file (see _Figure 18_ below) and save the pictures for retreival after you OKayed the _Picture meta data..._.

**Comment:** You should select the OK button when one of those meta data changes.  Otherwise, select the cancel button.  If the meta data did not change, but you added pictures or deleted pictures, you may still run through the process of reloading all pictures.

### Picture buffer depth...

![Figure 17](https://github.com/avifarah/Rotate.Pictures/blob/master/images/PictureBufferDepth.png)

**Comment:** The dialog does not have taskbar, but you may drag it by selecting, holding and dragging any background area.

Setting the buffer depth is equivalent to setting the value of configuration key “Max picture tracker depth”

```XML
<add key="Max picture tracker depth" value="1000" />
```

Dialog view will not accept a negative number, 0 or non-number values.  If you set the value in the configuration file to anything but a string of digits (a positive number) then the buffer depth will default to 1000.  I tested the picture buffer depth with a depth of 32,000 and the program worked well.  In all fairness, I did not wait for all 32K pictures to pass by to see what happens when all this memory is consumed.  I doubt that anyone will need to go as far back as 1,000 frames in picture history.  The deeper your picture depth is the more memory will be required to keep the history in memory.

### Rotate pictures on start

When displaying pictures the rotation may be in **rotate** mode or **stand-still** mode.  This item controls that mode option upon initial running of the program.  After the program is running you may toggle this mode by selecting the picture (with a mouse click), press the space bar when focus is on the entire window or select the traffic light circle, one icon left of the right arrow at the bottom, right of the display, as per _Figure 3_ ![Figure 3](https://github.com/avifarah/Rotate.Pictures/blob/master/images/RotatingMode.png)

This item is equivalent to setting the value of the configuration key “On start image rotating”

```XML
<add key="On start image rotating" value="True" />
```

### Manage no-display pictures-list...

The red-circle-with-a-backslash-line-through-it-on-a-white-background button, the third icon from the right, in _Figure 4_ ![Figure 4](https://github.com/avifarah/Rotate.Pictures/blob/master/images/StillMode.png), allows you to select the current picture not to be selected in the random rotation.  This option will not delete the picture from your collection.

The **Manage no-display pictures-list…** manages that list.
![Figure 18](https://github.com/avifarah/Rotate.Pictures/blob/master/images/NoDisplayPictures.png)
[_Figure 18_]

The menu option for displaying this dialog will not be available while the program reads the collection of pictures.  This is because the index to the pictures is not complete until the collection is completely read.

The columns of the list of pictures is (see _Figure 18_ above):

* Garbage-can icon that allows the user to remove the picture from the do-not-display-list
* Icon size display of the picture itself
* Index of picture.  This is an internal index that will change if you add or subtract pictures from your collection.
* File path of picture

If the collection changes then when the user restarts the program, then the index assigned to the pictures will change.  As such, the user could save the collection of paths and retrieve them.  The process of retrieving the pictures generates appropriate indices.

Selecting the garbage-can to the left of the picture will remove the picture from the do-not-display list.  The program will display the path in the **Add Picture-File-Path to NoDisplay** textbox, below the collection.  The **Add to NoDisplay** button will allow you to reverse the deletion action.  Obviously, the user may add pictures to the collection of do-not-display list by adding the path to the **Add Picture-File-Path to NoDisplay** textbox and selecting the **Add to NoDisplay** button.

Setting the **Repository File path** and selecting the **Save** button will save the collection of items not to be displayed any longer to the file path specified.  The **Retrieve** button will restore those do-not-display items to the do-not-display collection.
The **Clear** button will clear the do-not-display selection.

## The code

The solution is a relatively simple MVVM project, resulting in an executable that is less than a 1 MB. 

There is no substitute for reading the code, in here I will provide a touch upon some of the key concepts behind the code design.

### Model

![Figure 19](https://github.com/avifarah/Rotate.Pictures/blob/master/images/Model.jpg)

The model, represented by the **PictureModel** class, is a file name repository.  **PictureModel** relies on the **PictureCollection** class that stores all the file names in the directories provided in the "Initial Folders" of the configuration file, filtered by the allowable extensions.

The model also relies on the **SelectionTracker** class that stores the file names that were displayed and allow for back and forth motion of pictures using the arrows in the bottom bar.

Lastly, the model also relies on the **PicturesToAvoidCollection** class to keep track of the pictures to avoid displaying.

The ViewModel, **MainWindowViewModel**, holds a reference to the model, though it does not instantiate the class. which is left to a factory:

`_model = (PictureModel)ModelFactory.Inst.Create("PictureFileRepository");`

The model, **PictureModel**, loads the pictures asynchronously:

`_taskModel = Task.Run(() => RetrievePictures(), _cts.Token);`

Thereafter the pictures are selected in a random fashion:
```
var cnt = _picCollection.Count;
var index = _rand.Next(cnt);
return _picCollection[index];
```

### ViewModel

![Figure 20](https://github.com/avifarah/Rotate.Pictures/blob/master/images/ViewModel.jpg)

The ViewModel, for example **MainWindowViewModel** drives the View, **MainWindow**.  The ViewModel section includes other window controls, that are used to display and alter information provided in the .config file.

### Communication between the ViewModels

The purpose of the MVVM pattern is to separate concerns between the disparate logical components, so the View is responsible for the display of information only.  The information to be displayed comes from the model that is responsible for retrieving and saving the data, which is separate from the “glue” between them called the ViewModel.

However, at times, we need to communicate between the various ViewModel components and we should not let one ViewModel component hold an instance of another ViewModel component.  The communication between the ViewModel components is done through a Messenger, creatively named **Messenger**.

The recipient of a message needs to register and potentially unregister the message.  Between the time that the message is registered and before it is unregistered, any class can send the registered message to be handled by the class that registered to handle the message.

The best way to understand how the registration is done see the class **MessengerTest** in the **UnitTestRotate.Pictures** project.
![Figure 21](https://github.com/avifarah/Rotate.Pictures/blob/master/images/MessengerTest.jpg)

The ViewModel **FileTypesToRotateViewModel**, for example, registers the message **SelectedMetadataMessage** and processes requests as follows:

#### Step 1

The recepient of the message registers the message:

```
Messenger<SelectedMetadataMessage>.Instance.Register(
    this, OnMetaDataProcess, MessageContext.SelectedMetadataViewModel);
```

The third (3rd) parameter, **MessageContext.SelectedMetadataViewModel**, is a string used as context for the message.  Context, in this scenario, is a differentiating mechanism for messages.  The very same message may have different processing depending on the context.

This registering class, **FileTypesToRotateViewModel**, cannot handle messages until it registers the message handling, which happens when the class is instantiated.

#### Step 2

Upon selecting the menu item Tools / Pictures meta data… ![Figure 22](https://github.com/avifarah/Rotate.Pictures/blob/master/images/ToolsMenu.png)  The command processing for this menu item, part of the MainWindowViewModel, calls: 

```C#
_pictureMetadataSvc.ShowDetailDialog(metaData);
```

Where the parameter, **metaData**, is the data needed to populate the View, **FileTypesToRotateView** and **_pictureMetadataSvc** is an instance of the service class, **FileTypeToRotateService**, responsible for displaying the **FileTypesToRotateView** window, as a dialog.  The **metaData** parameter will be passed on in the **SelectedMetadataMessage** message, after the **FileTypesToRotateView** window was created by the service, **FileTypeToRotateService**.  The metaData will be sent via the following message:

```C#
Messenger<SelectedMetadataMessage>.Instance.Send(
    new SelectedMetadataMessage(metadata), MessageContext.SelectedMetadataViewModel);
```

#### Step 3

**FileTypesToRotateViewModel**’s callback method, **OnMetaDataProcess** (see Step 1 registration), processes the message, in our case the callback displays the information within the window, **FileTypesToRotateView**.

### On the way back

When the user selects the OK button, in the **FileTypesToRotateView** class, the above three (3) steps are used again to update the result of the window.  The main window’s ViewModel, **MainWindowViewModel**, register this same **SelectedMetadataMessage** but a different context.

#### Step 1

Register the **SelectedMetadataMessage** is register in the MainWindow, now the MainWindow is the recepient of the message.

```C#
Messenger<SelectedMetadataMessage>.Instance.Register(
    this, OnSetMetadataAction, MessageContext.SetMetadata);
```

#### Step 2
The handling of the OK button in the **FileTypesToRotateViewModel** sends:

```C#
await Task.Run(() => Messenger<SelectedMetadataMessage>.Instance.Send(
    new SelectedMetadataMessage(metadata), MessageContext.SetMetadata));
```

Then still part of handling the OK button, **FileTypesToRotateViewModel** unregisters from the **SelectedMetadataMessage** message:

```C#
Messenger<SelectedMetadataMessage>.Instance.Unregister(
    this, MessageContext.SelectedMetadataViewModel);
```

The Unregister is necessary, otherwise every time the window **FileTypesToRotateView** is instantiated a new call to the register will happen which will duplicate and triplicate the handling.

#### Step 3 

MainWindowViewModel handles the updates from the FileTypesToRotateViewModel.

## View

### Satisfying the MVVM equation

The views are Xaml defined controls.  Each View control instantiates the appropriate ViewModel class and assigns its DataContext to it.  However, the View does not instantiate the ViewModel directly, it calls a factory class.

```C#
	DataContext = VmFactory.Inst.Create(this);
```

The **VmFactory** class is a simple class using reflection to instantiate the ViewModel class.

### Handling Errors

The FileTypesToRotateView needs to handle errors.  The XAML file adds the following template

```C#
<Grid.Resources>
   <Style TargetType="{x:Type TextBox}">
      <Setter Property="Validation.ErrorTemplate">
         <Setter.Value>
            <ControlTemplate>
               <StackPanel>
                  <AdornedElementPlaceholder>
                     <Border BorderBrush="Red" BorderThickness="2"/>
                  </AdornedElementPlaceholder>
                  <ItemsControl ItemsSource="{Binding}">
                     <ItemsControl.ItemTemplate>
                        <DataTemplate>
                           <TextBlock x:Name="ErrorText"
                              Text="{Binding ErrorContent}"
                              Foreground="Red"/>
                        </DataTemplate>
                     </ItemsControl.ItemTemplate>
                  </ItemsControl>
               </StackPanel>
            </ControlTemplate>
         </Setter.Value>
       </Setter>
   </Style>
</Grid.Resources>
```

Which paints the border of the TextBox containing the error red and displays the error message under the TextBox.

The TextBox that is needs to opt into the error program needs to mark its binding with `ValidatesOnDataErrors=True`, and potentially `ValidatesOnExceptions=True`, as follows:

```XML
<TextBox x:Name="InitialFolder" Grid.Row="1" Grid.Column="1" 
   Grid.ColumnSpan="2" Margin="0,3,2,16"
   Text="{Binding PictureFolders, 
   Mode=TwoWay, UpdateSourceTrigger=PropertyChanged, 
   ValidatesOnDataErrors=True, ValidatesOnExceptions=True}"
   ToolTip=
      "You may specify more than one full-pathed folder.  Folders are semicolon separated" 
   ToolTipService.ShowDuration="30000" />
```

Then the VM, **FileTypesToRotateViewModel**, in addition to implementing the **INotifyPropertyChanged** it needs to implement **IDataErrorInfo**.

I accomplished it through a class, **ViewModelBase**, that **FileTypesToRotateViewModel** inherits.

The **ViewModelBase** implements both **INotifyPropertyChanged** and **IDataErrorInfo**.  We will concentrate on the **IDataErrorInfo**.  The **IDataErrorInfo** calls for two (2) properties:
```
public string this[string propertyName] { get { ... } }

public string Error { get { ... } }
```

They way the **ViewModelBase** class implements it is separating the base class from the rules.  The base class defines an **ErrBinder** class and a dictionary of (property name, **ErrBinder** instance), **_errBinderMap**:

```C#
private readonly Dictionary<string, ErrBinder> _errBinderMap = new Dictionary<string, ErrBinder>();
```

Then a rule agnostic **AddRule** method:

```C#
protected void AddRule(string propertyName, Func<bool> ruleDelegate, string errorMessage)
{
    var rv = new ErrBinder(ruleDelegate, errorMessage);
    _errBinderMap.Add(propertyName, rv);
}
```

That is used by the VM class, **FileTypesToRotateViewModel**.  This VM class knows what the rules should be and as such defines them.

The **ErrBinder** class’s main function is to allow an error evaluation upon request through the method: **ErrEvaluate()**.

```C#
private class ErrBinder
{
    private readonly Func<bool> _ruleValidate;
    private readonly string _message;

    internal ErrBinder(Func<bool> ruleValidate, string message)
    {
        _ruleValidate = ruleValidate;
        _message = message;
    }

    internal string Error { get; set; }

    internal bool HasError { get; set; }

    internal void ErrEvaluate()
    {
        Error = null;
        HasError = false;
        try
        {
            var rc = _ruleValidate();
            HasError = !rc;
            if (rc) return;

            Error = _message;
            HasError = true;
        }
        catch (Exception e)
        {
            Error = e.Message;
            HasError = true;
        }
    }
}
```

Now, filling in the implementation of **IDataErrorInfo** is easy:

```C#
public string this[string propertyName]
{
    get
    {
        if (!_errBinderMap.ContainsKey(propertyName)) return null;
        _errBinderMap[propertyName].ErrEvaluate();
        return _errBinderMap[propertyName].Error;
    }
}

public string Error
{
    get
    {
        var errors =
            _errBinderMap.Values
            .Where(b => b.HasError)
            .Select(b => b.Error);
        return string.Join(Environment.NewLine, errors);
    }
}
```

In addition we need a **HasErrors** property, this method will allow us to set the **CanExecute** method on the OK button of the form.

```C#
protected bool HasErrors
{
    get
    {
        var values = _errBinderMap.Values.ToList();
        values.ForEach(b => b.ErrEvaluate());
        return values.Any(b => b.HasError);
    }
}
```

## Points of interest

There are two types of extensions that we filter on: the still pictures extensions and the motion pictures extensions, therefore we need to filter all files based on the union of both sets of extensions.  Linq provides a **Union()** method.  This Linq **Union()** needs to compares objects for equality, so in our extensions case, it is sting comparison which, by default is case sensitive.  We are looking for case insensitive comparison, “.mov” is the same as “.MOV”.

Linq provides a **Union()** overload method with the following signature:

```C#
public static IEnumerable<TSource> Union<TSource>(this IEnumerable<TSource> first,
	IEnumerable<TSource> second, IEqualityComparer<TSource> comparer)
```

See the site [http://sourceof.net](http://sourceof.net), where Microsoft publishes the source code to .Net, then search for **Enumerable.Union**, searching for Union only yields too many hits.

At this point we can provide a specific solution for our problem at hand but what we really would like is a generic solution where we could write the **Union()** method as follows:

```C#
_stillExt.Union(_motionExt,
    (x, y) => string.Compare(x, y, StringComparison.OrdinalIgnoreCase) == 0);
```

This is possible by defining our own **LinqExtensions** static class

```C#
public static class LinqExtensions
{
    public static IEnumerable<TSource> Union<TSource>(
        this IEnumerable<TSource> first, 
        IEnumerable<T> second, 
        Func<TSource, TSource, bool> cmpr)
    {
        // This method calls Linq’s Union
        return first.Union(second, new LinqComparer<TSource>(...));
    }
}
```

**LinqComparer** will be a class that inherits from `IEqualityComparer<in T>` (see [http://sourceof.net](http://sourceof.net)).  The `IEqualityComparer<in T>` interface demands implementation of:

```C##
bool Equals(T x, T y);
int GetHashCode(T obj);
```

So, for example:

```C#
public class LinqComparer<TSource> : IEqualityComparer<TSource>
{
    private readonly Func<TSource, TSource, bool> _linqCmp;

    public LinqComparer(Func<TSource, TSource, bool> cmp)
    {
        _linqCmp = cmp ?? throw new ArgumentException(
            @"comparison function may not be null ", nameof(cmp));
    }

    public bool Equals(TSource x, TSource y) => _linqCmp(x, y);
    public int GetHashCode(TSource x) => 0;
}
```

This last `GetHashCode(TSource x) => 0` is an issue for a large set, a return of 0 for every `GetHashCode()` means that a full comparison will be done on every comparison, as opposed to leverage integer comparison via the HashCode.

As such we will include a different approach.  **LinqComparer** will be as follows:

```C#
public class LinqComparer<TSource> : IEqualityComparer<TSource>
{
    private readonly Func<TSource, TSource, bool> _linqCmp;
    private readonly Func<TSource, int> _hashCode;

    public LinqComparer(Func<TSource, TSource, bool> cmp, 
        Func<TSource, int> hashCode = null)
    {
        _linqCmp = cmp ?? throw new ArgumentException(
            @"comparison function may not be null", nameof(cmp));
        _hashCode = hashCode ?? (T => 0);
    }

    public bool Equals(TSource x, TSource y) => _linqCmp(x, y);
    public int GetHashCode(TSource x) => _hashCode(x);
}
```

And the **LinqExtensions** class will be:

```C#
public static class LinqExtensions
{
    public static IEnumerable<T> Union<T>(
        this IEnumerable<T> a,
        IEnumerable<T> b,
        Func<T, T, bool> cmpr, 
        Func<T, int> hashCode = null) => 
            a.Union(b, new LinqComparer<T>(cmpr, hashCode));
}
```

Now calling the **Union** method is formed as follows:

```C#
_stillExt.Union(_motionExt,
    (x, y) => string.Compare(x, y, StringComparison.OrdinalIgnoreCase) == 0),
    x => x.ToLower().GetHashCode());
```

And **LinqComparer** is as follows:

```C#
public class LinqComparer<TSource> : IEqualityComparer<TSource>
{
    private readonly Func<TSource, TSource, bool> _linqCmp;
    private readonly Func<TSource, int> _hashCode;

    public LinqComparer(Func<TSource, TSource, bool> cmp, 
        Func<TSource, int> hashCode = null)
    {
        _linqCmp = cmp ?? throw new ArgumentException(
            @"comparison function may not be null", nameof(cmp));
        _hashCode = hashCode ?? (T => 0);
    }

    public bool Equals(TSource x, TSource y) => _linqCmp(x, y);
    public int GetHashCode(TSource x) => _hashCode(x);
}
```

Achieving our goal of using a lambda expression for the comparison of the **Union()** method.

## Conclusion

We have achieved separation of concerns and a working picture rotation application.
