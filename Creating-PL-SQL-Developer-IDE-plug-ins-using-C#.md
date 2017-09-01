PL/SQL Developer IDE plug-in documentation states, that:
> A Plug-In is a DLL, so if you are using a programming language that can create DLL’s, you can create
> PL/SQL Developer Plug-Ins.

Using C# as a programming language to create a plug-in in this case is not straightforward. The main reason for that is the fact, that C# is managed language and PL/SQL Developer IDE is written in the unmanaged language. So to create a plug-in which will be recognized as such by the PL/SQL Developer, 2 obstacles must be overcome:
1. Export DLL functions in C++ style.
2. C# must be able to call the PL/SQL Developer callback function by its pointer, which PL/SQL Developer passes to a plug-in when calling `RegisterCallback`.
