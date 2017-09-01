Allround Automations PL/SQL Developer IDE (further referenced as PL/SQL Developer) can be extended using plug-ins. PL/SQL Developer is shipped with some sample plug-ins and an API reference. Those plug-ins are written in C++ and Delphi &mdash; unmanaged languages. But what if one wants to create a plug-in using C# programming language which is managed?

According to PL/SQL Developer plug-in documentation:
> A Plug-In is a DLL, so if you are using a programming language that can create DLL's, you can create PL/SQL Developer Plug-Ins.

Using C# as a programming language to create a plug-in in this case is not straightforward. The main reason for that is the fact, that C# is managed language and PL/SQL Developer is written in the unmanaged language. Thus to create a plug-in which will be recognized as such by the PL/SQL Developer, 2 obstacles must be overcome:
1. Export DLL functions in C++ style.
2. C# must be able to call the PL/SQL Developer callback function by its pointer, which PL/SQL Developer passes to a plug-in when calling `RegisterCallback`.

Since sample plug-ins which are shipped with PL/SQL Developer installation are also written in unmanaged languages, the main goal of plsql-developer-plugin-net project is to fill the gap and provide documentation and a sample plug-in.
