This guide walks you through the basic steps of generating a DbContext and entity classes for an Azure SQL or SQL Server database. For detailed instructions see [the wiki](https://github.com/ErikEJ/EFCorePowerTools/wiki/Reverse-Engineering)

A [10 minute YouTube based version](https://www.youtube.com/watch?v=1g79ZbeEeL8) of this guide is also available.

- Install EF Core Power Tools via the `Extensions/Manage Extensions` menu inside Visual Studio.

- Right click a project in Solution Explorer, select `EF Core Power Tools/Reverse Engineer` or press Ctrl+Shift+A, select the `Data` folder, and select the `EF Core Database First Wizard`

- Connect to your existing database via the Add button (or pick an existing connection from the drop down list)

![](https://raw.githubusercontent.com/ErikEJ/EFCorePowerTools/master/img/wiz1.png)

- Choose database objects, you can use the top checkbox to select all objects

![](https://raw.githubusercontent.com/ErikEJ/EFCorePowerTools/master/img/wiz2.png)

- Choose options, or just accept the defaults

![](https://raw.githubusercontent.com/ErikEJ/EFCorePowerTools/master/img/wiz3.png)

- Click OK, and C# DbContext and entity classes will be generated in the current project.

You can now start coding with EF Core and LINQ:


```csharp
using var db = new ChinookContext();

var hairAlbum = db.Albums.Where(a => a.Title == "Hair").FirstOrDefault();
```

If you do not use Visual Studio, I also have a [command line version](https://github.com/ErikEJ/EFCorePowerTools/blob/master/src/Core/efcpt.8/readme.md) of this tool
