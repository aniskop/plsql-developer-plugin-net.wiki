This article focuses on and explains in details the process of registering a callback, because it is tricky. Calling the callback is straightforward.

# Concepts

PL/SQL Developer provides API, which can be called from your plug-in. Those procedures and functions are called callbacks. PL/SQL Developer provides the plug-in with the pointers to all those callbacks. Plug-in calls those procedures and functions by their pointers &mdash; in C# [delegates](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/) are used for this purpose.

In order to call PL/SQL Developer's API from your plug-in:
1. Declare a delegate.
2. Declare a class member of that delegate type.
3. Register the callback of interest. In other words, assign the pointer to the delegate variable.
4. Use class member variable to call the callback.

The first 2 steps &mdash; declaring a delegate and a class member &mdash; are simple. Delegate's signature must match the signature of the desired callback. See [[Mapping function signatures|Mapping-function-signatures]] for details.

Using delegates for calling the callbacks is also easy and straightforward. You can refer to the official [Using Delegates](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/using-delegates) article for details.

Registering a callback is where all magic happens. Callbacks are registered within `RegisterCallback` method, which must be exported:

```csharp
[DllExport("RegisterCallback", CallingConvention = CallingConvention.Cdecl)]
public static void RegisterCallback(int index, IntPtr function);
```

PL/SQL Developer calls `RegisterCallback` and passes the unique callback index (`int index`) and the pointer (`IntPtr function`) for calling the callback. `IntPtr` is C# data type for unmanaged pointers.

`RegisterCallback` is called with all the possible index values (roughly 250 times, depending on the version of IDE). Your plug-in does not need all of them. Use `index` parameter and `if` or `switch` statement to distinguish only the callbacks you need. It is recommended to declare constants for those indices to improve the code readability.

```csharp
private const int CREATE_WINDOW_CALLBACK = 20;
private const int SET_TEXT_CALLBACK = 34;

[DllExport("RegisterCallback", CallingConvention = CallingConvention.Cdecl)]
public static void RegisterCallback(int index, IntPtr function)
{
    switch (index)
    {
        case CREATE_WINDOW_CALLBACK:
            //register callback
            break;
        case SET_TEXT_CALLBACK:
            //register callback
            break;
    }
}
```

To know what index the callback is assigned, refer to "PL/SQL Developer Plug-In interface Documentation". The document contains the table (roughly at page 7) where all callbacks are listed. The first column, which is number, is the index of the callback.

Use `Marshal.GetDelegateForFunctionPointer` to register the callback &mdash; assign the unmanaged pointer to the delegate variable.

```csharp
createWindowCallback = (IdeCreateWindow)Marshal.GetDelegateForFunctionPointer(function, typeof(IdeCreateWindow));
```

The reason for that is the fact, that delegates are pointers to C# managed memory area, but PL/SQL Developer's provided pointers are outside the managed memory.

# Example

The code fragment from the demo plug-in demonstrates the process of registering the callbacks of interest and calling them in `CreateSqlWindow` method. You can see the full code in  [DemoPlugin.cs](https://github.com/aniskop/plsql-developer-plugin-net/blob/master/PlsqlDeveloperPluginNet/DemoPluginNet/DemoPlugin.cs).

```csharp
using System;
using RGiesecke.DllExport;
using System.Runtime.InteropServices;

namespace DemoPluginNet
{
    delegate void IdeCreateWindow(int windowType, string text, [MarshalAs(UnmanagedType.Bool)] bool execute);

    [return: MarshalAs(UnmanagedType.Bool)]
    delegate bool IdeSetText(string text);

    public class DemoPlugin
    {
        private static IdeCreateWindow createWindowCallback;
        private static IdeSetText setTextCallback;

        [DllExport("RegisterCallback", CallingConvention = CallingConvention.Cdecl)]
        public static void RegisterCallback(int index, IntPtr function)
        {
            switch (index)
            {
                case CREATE_WINDOW_CALLBACK:
                    createWindowCallback = (IdeCreateWindow)Marshal.GetDelegateForFunctionPointer(function, typeof(IdeCreateWindow));
                    break;
                case SET_TEXT_CALLBACK:
                    setTextCallback = (IdeSetText)Marshal.GetDelegateForFunctionPointer(function, typeof(IdeSetText));
                    break;
            }
        }
        public void CreateSqlWindow()
        {
            createWindowCallback(1, "", false);
            setTextCallback("select 'Hello world!' from dual");
        }
    }
}
```
