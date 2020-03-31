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

## Changing how Vector values are displayed: stl.natvis
Natvis file are simple xml file. You may create as many natvis file as you want to 

`<?xml version="1.0" encoding="utf-8"?>
<AutoVisualizer xmlns="http://schemas.microsoft.com/vstudio/debugger/natvis/2010">
  <Type Name="std::vector&lt;&gt;">
    <UIVisualizer ServiceId="{5452AFEA-3DF6-46BB-9177-C0B08F318025}" Id="1" />
  </Type>

  <Type Name="std::vector&lt;*&gt;">
    <Intrinsic Name="size" Expression="_Mypair._Myval2._Mylast - _Mypair._Myval2._Myfirst" />
    <Intrinsic Name="capacity" Expression="_Mypair._Myval2._Myend - _Mypair._Myval2._Myfirst" />
    <DisplayString>{{ MySize={size()} }}</DisplayString>
    <Expand>
      <Item Name="[capacity]" ExcludeView="simple">capacity()</Item>
      <Item Name="[allocator]" ExcludeView="simple">_Mypair</Item>
      <ArrayItems>
        <Size>size()</Size>
        <ValuePointer>_Mypair._Myval2._Myfirst</ValuePointer>
      </ArrayItems>
    </Expand>
  </Type>

</AutoVisualizer>
`


