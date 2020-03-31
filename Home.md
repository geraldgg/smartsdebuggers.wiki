Welcome to the SmartsDebuggers wiki!

Visual studio propose a lot of tools to enhance debugging experience.
Purpose of this project is to make you discover some of these tools, our main goal being to display image buffers directly during debug:
* Natvis files: These are XML configuration files, interpreted by debugger to:
   * Change how specific data types are displayed:
      * Define the "display string", i.e. the string summarizing data content
      * Create a specific detailed view
         * Format field values
         * Regroup fields
         * Add pseudo fields containing computed values
   * Associated external viewer to data types.
* Image watch extension: this a generic extension to display image data. It can be used freely but is not open source and cannot be distributed here.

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


