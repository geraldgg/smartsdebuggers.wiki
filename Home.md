##### Table of Contents  
[Setup](#setup)  
[Changing how std::vector values are displayed](#vector)  
[Changing how UtilsImg are displayed](#utilsimg)  
[Better display of C-style arrays](#arrays)  
[Showing APIImage in Image Watch](#apiimage)  
[Going further](#further)  
[Links](#links)  

Visual studio propose a lot of tools to enhance debugging experience.
This projects show how to display image contained in some data structure during debug, using two of these tools:
* Natvis files: these are XML configuration files, interpreted by debugger to:
   * Change how specific data types are displayed:
      * Define the "display string", i.e. the string summarizing data content
      * Create a specific detailed view
         * Format field values
         * Regroup fields
         * Add pseudo fields containing computed values
   * Associated external viewer to data types.
* Image watch extension: this is a generic extension to display image data.

<a name="setup"/>

## Setup
* Natvis files:
Simply copy all *.natvis files inside `C:\Users\<username>\Documents\Visual Studio 2017\Visualizers` folder.

* Image watch: To install this extension...
1. Open MsDev
2. Open menu `Tools -> Extensions and updates...`
3. Select 'Visual Studio market place'
![extentions menu](images/menu-Tools-ExtentionsAndUpdate.png)
4. Type in "Image watch" in search box
![Extension window](images/menu-Extentions-ImageWatch.png)
If extension is not yet installed, click the "Download" button.
Note: This extension can be used freely but is not open source (source is not available).

<a name="vector"/>

## Changing how std::vector values are displayed: stl.natvis
Natvis file are simple xml files giving instructions to debugger on how to display chosen data type.
For example let change how instance of std::vector are displayed using stl.natvis file. Simply open it in notepad++ to see full code...
![stl.natviz xml file content](images/STL-natvis.png)

The 'Type' tag defines the data type to which the rule applies, here any `std::vector<*>` i.e. vector for any template type.
This configuration file does not change much, without stl.natvis a std::vector instance is displayed like this.
![How std::vector are displayed without natvis](images/STL-WithoutNatvis.png)

With the configuration file, the instance display string contains "MySize" instead of "size":
![Vector instance display string with natvis](images/STL-WithNatvis1.png)

Detailed view does not change much from original one, but if you add instance in 'watcher' panel, you can choose the 'simple' view by adding `, view(simple)` after the instance name. In this view the Size and Capacity member has been removed as instructed by natvis file.
![Vector instance detailed view with natvis](images/STL-WithNatvis2.png)

The same technique can be used to rename members, change displayed values and more. See [Microsoft page on Natvis](https://docs.microsoft.com/fr-fr/visualstudio/debugger/create-custom-views-of-native-objects?view=vs-2017&redirectedfrom=MSDN) for much more details on what can be done with natvis.

The next sample shows how to use natvis to call external extension.

<a name="utilsimg"/>

## Changing how UtilsImg are displayed

In our use case we have a data structure containing an image in a internal format (3 planes for each RGB color). The idea is to write a natvis asking debugger to call Image Watch extension and adding sufficient information in natvis so that Image Watch knows how to display it.

Without natvis the utils.img data instance looks like:
![utilsImg detailed view without natvis](images/UtilsIMG-WithoutNatvis1.png)

In details:
![utilsImg detailed view without natvis](images/UtilsIMG-WithoutNatvis2.png)

When using natvis, the summary looks like this:
![UtilsImg summary with natvis](images/UtilsIMG-WithNatvis1B.png)

In the summary there is a little icon representing a magnifying glass. Menu `Add to Image Watch` appears when clicking on it.
![UtilsImg summary with natvis, Image watch opened](images/UtilsIMG-WithNatvis1.png)

At first the image is black, because only two colors out of 256 possible, are used. Use local menu `Auto Maximize Contrast`...
![Local menu](images/UtilsIMG-InImageWatch-MaximiseContrast.png)

... to see the image properly.
![Image properly displayed in Image Watch](images/UtilsIMG-InImageWatch-MaximiseContrastDone.png)

<a name="arrays"/>

## Better display of C-style arrays
Arrays that are dynamically allocated are displayed as pointers in debugger.
In the example below, UtilsList->field is a malloc-ed pointer to an array of char*. Standard debugging gives only the first element.

![UtilsList->field view without natvis](images/no-array.PNG)

To add UtilsList in natvis and display field as an array, use a Synthetic that contains an ArrayItems, size of array is known (n_var). Using Synthetic will allow to make the field expandable, as a normal array :

![UtilsList->field view without natvis](images/natvisarray.PNG)

![UtilsList->field view with natvis](images/array.png)

<a name="apiimage"/>

## Showing APIImage in Image Watch

Now we have another internal image format (a single pane with a succession of RGB values triplets) that we want to display. Using another Natvis, we can instruct debugger to call same Image Watch with this new structure.

![API Image inside Image Watcher](images/ImgFormat-WithNatvis3ImageWatch.png)


***

<a name="further"/>

## Going further...

Is it possible to integrate image display further ? By designing our own extension with specific feature for example ?

Well we try, hard, during two days. While this is surely possible, it require more knowledge on MSDev debugger that we can acquire in such a short time.

Maybe next time!

<a name="links"/>

## Links 
https://docs.microsoft.com/en-us/visualstudio/debugger/viewing-data-in-the-debugger?view=vs-2019  
https://imagewatch.azurewebsites.net/ImageWatchHelp/ImageWatchHelp.htm  
https://marketplace.visualstudio.com/items?itemName=VisualCPPTeam.ImageWatch2017  
https://sourceforge.net/projects/nativeviewer/  
https://code.visualstudio.com/docs/cpp/natvis  
https://github.com/ershovdz/HabraLineDebugVisualizer  
https://web.archive.org/web/20140811224623/https://code.msdn.microsoft.com/Writing-graphical-debugger-a17e3d75/view/SourceCode#content  


