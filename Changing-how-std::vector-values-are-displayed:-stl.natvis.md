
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