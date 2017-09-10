**plsql-developer-plugin-net** is the project which goal is providing documentation, tips & hints,  demonstrating and explaining how plug-ins for PL/SQL Developer IDE can be created using C# programming language.

# Requirements
* Microsoft Windows OS.
* Microsoft Visual Studio to build plug-ins.
* PL/SQL Developer IDE to run the plug-ins.

For this project plug-in has been built using:
* Windows 7 OS (32-bit).
* Visual Studio 2015 Community Edition.
* PL/SQL Developer 10 (32-bit).

Any other versions of Windows OS, Visual Studio and PL/SQL Developer should also be good.

# Starting point

If you are absolutely new to creating plug-ins for PL/SQL Developer, it is recommended to read the entire "Main concepts" chapter, starting from [[Anatomy of the plug-in|Anatomy-of-the-plugin]], which describes the main API you'll need, and then going through the rest of the topics in the chapter.

If you know how PL/SQL Developer plug-ins are created in other languages, for instance, C++, Delphi, you can skip the [[Anatomy of the plug-in|Anatomy-of-the-plugin]] and read [[Exporting DLL functions|Exporting-DLL-functions]], [[Using PL/SQL Developer callbacks|Using-PLSQL-Developer-callbacks]], [[Mapping function signatures|Mapping-function-signatures]], which desribe how things are done in C#.

Also feel free to study the source code and explanation of the demo plug-ins.

# Cann't wait creating your plug-in?

You can use [PluginTemplate.cs](https://github.com/aniskop/plsql-developer-plugin-net/blob/master/PluginTemplate.cs) &mdash; a template for quick start plug-in creation. File contains a set of `//TODO` comments so you don't miss the main steps of plug-in creation. `//TODO` comments are displayed in Visual Studio task list.
