This article answers a question &ndash; how to make the plug-in work, when it depends on the external assemblies.

It is rather rare case when the plug-in is almost self-contained and references only .NET Framework assemblies. More common case is when the  plug-in uses various frameworks to perform specific tasks. These frameworks usually come as C# assemblies (.dll files) via NuGet packages. Also the dependency may be a project in the same VS solution or just an external standalone .dll file.

There are 4 ways you can make your plug-in work, when it depends on external assemblies:
1. Use [Costura.Fody](https://www.nuget.org/packages/Costura.Fody/) to merge all dependencies into the plug-in assembly and distribute the plug-in as all-in-one assembly. This is the recommended solution because it is simple and just works. Also it is the most convenient way of distributing the plug-in since it contains of a single .dll file, which user must copy.
2. Copy the _dependencies_ to the application domain base directory. Usually it's PL/SQL Developer home directory.
3. Load dependencies into the .NET global assembly cache (GAC). This topic is not explained here.
4. Use reflection. This is the most inconvenient way of calling the dependencies.

# Merging assemblies with Costura.Fody
**DISCLAIMER**  
There are several solutions for merging C# assemblies ([Costura.Fody](https://www.nuget.org/packages/Costura.Fody/), [ILMerge](https://github.com/dotnet/ILMerge), [ILRepack](https://github.com/gluck/il-repack) etc).  Only some of them were tested.  
This article _does not_ state, that some of them are _good_ and the others are _bad_. While those solutions may work in other scenarios, and one may choose the solution that works for him/her, this article describes the solution, which works in the PL/SQL Developer context e.g. does not conflict with UnmanagedExports.Repack and makes resulting assembly be recognizable by the PL/SQL Developer as a plug-in.

Merging the assemblies:
1. Install [Costura.Fody](https://www.nuget.org/packages/Costura.Fody/) NuGet package.
2. Build the project.  
   First time in the output you'll get a warning, that `FodyWeavers.xml` is not found in the project root directory and the default one has been generated.  
   Add that file to your project:  in VS right-click your project, Add... > Existing Item..., choose FodyWeavers.xml.
3. Done.

[This article](https://tech.trailmax.info/2014/01/bundling-all-your-assemblies-into-one-or-alternative-to-ilmerge/) provides very short intro on Costura.Fody usage, which is actually enough for building PL/SQL Developer plug-in.

[DemoAssemblyMerge](https://github.com/aniskop/plsql-developer-plugin-net/tree/master/PlsqlDeveloperPluginNet/DemoAssemblyMerge) project demonstrates the concept.

# Copying dependencies
Just copy/paste dependencies (their .dll files) to the PL/SQL Developer home direcotry. More precisely, the base directory of the application domain `AppDomain.CurrentDomain.BaseDirectory`. Plug-in must be located in the plg-ins directory. The file layout must look like:
```none
PL/SQL Developer home/
   dependency1.dll
   dependency2.dll
   ...
   PlugIns/
     plugin.dll
```
