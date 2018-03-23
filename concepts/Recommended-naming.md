Programming best practices say, that meaningful names must be given to variables, methods, classes etc. Inevitably, all delegates, delegate varbiables and constants, which are used for PL/SQL Developer callbacks, must be assigned some names. Of course, different names, maching your naming convention, can be used since names do not affect signature. The aim of this article is to provide some recommendations on the naming, which helps keeping the relation with the original callback name, still preserving readability and maintainability of the code.

The main recommendations are:
* Looking at the name of the delegate you should easily map it to the name of the callback in the PL/SQL Developer's API documentation.
* Looking at the name of the delegate variable you should easily understand, which callback is being called.
* Looking at the name of the constant you should easily understand, index of which callback it holds.

As the example, IDE_RefreshMenus callback will be used in this article.

| Index    | Name             | Signature                     |
| ---------| -----------------|-------------------------------| 
| 64       | IDE_RefreshMenus | void IDE_RefreshMenus(int ID) |                   
              

# Naming the delegate

1. Take the original callback name (`IDE_RefreshMenus`).
2. Remove underscores (`IDERefreshMenus`).
3. Use PascalCase notation (`IdeRefreshMenus`).

```csharp
delegate void IdeRefreshMenus(int id);
```

Note that the name now matches C# notation and the original callback name is recognizeable (and pretty straightforward).

# Naming the delegate variable

1. Take the delegate name of the callback (`IdeRefreshMenus`).
2. Remove the prefix, which is one of the `Ide`, `Sql` or `Sys` (`RefreshMenus`).
3. Append `Callback` suffix (`RefreshMenusCallback`).
3. Use camelCase notation (`refreshMenusCallback`).

```csharp
private IdeRefreshMenus refreshMenusCallback;
```
Note, that:
* Name keeps straightforward mapping to the delegate.
* Original callback name is still recognizeable.
* You clearly distinct delegate from the variable.

# Naming the index constant

1. Take the original callback name (`IDE_RefreshMenus`).
2. Separate each word with the underscore (`IDE_Refresh_Menus`).
3. Make the name upper case (`IDE_REFRESH_MENUS`).
4. Append `_CALLBACK` suffix (`IDE_REFRESH_MENUS_CALLBACK`).

```csharp
public const int IDE_REFRESH_MENUS_CALLBACK = 64;
```

Note, that:
* Name keeps straightforward mapping to the delegate and the callback.
* Original callback name is still recognizeable.
