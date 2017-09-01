NuGet package [UnmanagedExports by Robert Giesecke](https://www.nuget.org/packages/UnmanagedExports) is used to export C# DLL functions in C++ style. The documentation is at [UnmanagedExports home page](https://sites.google.com/site/robertgiesecke/Home/uploads/unmanagedexports). Theoretically, any other NuGet package providing the same functionality or any other way should also work, but this tutorial uses UnmanagedExports. The demo plug-in also uses it (v1.2.7).

So, in order to export DLL function using UnmanagedExports, these steps must be accomplished:
1. Include UnmanagedExports package in your project. Just right-click on the project in Visual Studio, select "Manage NuGet packages...", find the package and install it. [Official doc](https://docs.microsoft.com/en-us/visualstudio/mac/nuget-walkthrough) explains this in details and pictures.
2. Set the building platform for your project to x86 (32-bit) or x64 (64-bit) (project properties, "Build" tab). AnyCPU is not OK, because AnyCPU assemblies cannot export functions. _Note:_ The demo plug-in uses x86.
3. Include `RGiesecke.DllExport` namespace &mdash; this comes from UnmanagedExports.
4. Include `System.Runtime.InteropServices` &mdash; this is C# namespace.
5. Make the desired method `public static`.
6. Decorate the desired method with `[DllExport]`. The function will be exported with the name, specified in `DllExport`, not the actual method name. Both names can match, but not necessarilly. See [UnmanagedExports home page](https://sites.google.com/site/robertgiesecke/Home/uploads/unmanagedexports) for usage details.

The resulting C# code should look like this:
```csharp
using System;
using RGiesecke.DllExport;
using System.Runtime.InteropServices;

namespace DemoPluginNet
{
    public class DemoPlugin
    {
        ...
        [DllExport("IdentifyPlugIn", CallingConvention = CallingConvention.Cdecl)]
        public static string IdentifyPlugIn(int id)
        {
        }
        ...
    }
}
```
__Hint:__ Sometimes it is not possible to install UnmanagedExports package in Visual Studio due to security policy restrictions (PowerShell scripts are not allowed to run). This may occur, for instance, when you are at workplace. To workaround this issue, prepare an empty project with UnmanagedExports package pre-installed at home and just copy it to the destination PC.

## Validating DLL exports
There are 2 ways:
1. Copy DLL to PL/SQL Developer plug-ins directory.
2. Use `dumpbin.exe` to check exports.

The first way is the simpliest &mdash; copy the DLL to PL/SQL Developer plug-ins directory and restart the IDE. If DLL has been recognized by the IDE, the plug-in name will appear in Plug-In Manager (Tools > Configure Plug-Ins...):
![Plugin Manager](./images/plugin_manager.png)

The second way is to use `dumpbin.exe` utility which comes with Visual Studio and is located in &lt;Visual Studio home&gt;\VC\bin directory. Simply run it in command prompt (on your PC paths may be different):
```
cd F:\Microsoft Visual Studio 14.0\VC\bin
dumpbin /exports "C:\Program Files\PLSQL Developer\PlugIns\DemoPluginNet.dll"
```

In the output list of exports you must see _all the methods_ you've decorated with `[DllExport]`. The output should be like this:
```
Microsoft (R) COFF/PE Dumper Version 14.00.23506.0
Copyright (C) Microsoft Corporation.  All rights reserved.

Dump of file C:\Program Files\PLSQL Developer\PlugIns\DemoPluginNet.dll

File Type: DLL

  Section contains the following exports for \DemoPluginNet.dll

    00000000 characteristics
    59A8FB3F time date stamp Fri Sep  1 09:16:31 2017
        0.00 version
           0 ordinal base
           5 number of functions
           5 number of names

    ordinal hint RVA      name

          4    0 000035FE About
          3    1 000035EE CreateMenuItem
          0    2 000035BE IdentifyPlugIn
          2    3 000035DE OnMenuClick
          1    4 000035CE RegisterCallback

  Summary

        2000 .reloc
        2000 .rsrc
        2000 .sdata
        2000 .text
```
