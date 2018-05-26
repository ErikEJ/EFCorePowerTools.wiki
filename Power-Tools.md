Useful design-time DbContext features, added to the Visual Studio Solution Explorer context menu.

[Watch demo on Channel 9](https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Entity-Framework-Power-Tools)

[Download from Visual Studio MarketPlace](https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools)

[Download daily build](http://vsixgallery.com/extensions/f4c4712c-ceae-4803-8e52-0e2049d5de9f/extension.vsix)

![pt](https://github.com/ErikEJ/EFCorePowerTools/blob/master/img/efcreveng0.png)
      
## Add DbContext Model Graph

Adds a DGML graph of the DbContext(s) in you project, that allows you to inspect the relationships and properties on your DbContext Model.

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng3.png)

## View DbContext Model DDL SQL

Allows you to view the SQL CREATE script in order to create the current DbContext Model.

## Working with .NET Standard 2.0 libraries

You cannot use the two features above with .NET Standard 2.0 libraries, as this project type does not produce any executable build output. 

The following workarounds are available:
- Target .NET Core 2.0 also:
    
`    <TargetFrameworks>netcoreapp2.0;netstandard2.0</TargetFrameworks>`

(Notice the added "s"!) - TargetFramework**s**

- Use the AsDgml() extension method described below.

## Add AsDgml() extension method

This menu item installs a NuGet package, that adds the AsDgml() extension method to any derived DbContext. 

The method will create a DGML graph of your DbContext Model, that you can view in the Visual Studio DGML viewer.

You can add code like this to in a Unit Test or similar to create the diagram:

````csharp
    using (var myContext = new MyDbContext())
    {
        var path = Path.GetTempFileName() + ".dgml";
        File.WriteAllText(path, myContext.AsDgml(), Encoding.UTF8);
        Process.Start(path);
    }
````

[This code sample demonstrates using AsDgml to generate a dgml of the context when you visit a ASP.NET Core controller](https://gist.github.com/redwards510/a26276218be2b9d104e5e590ebed5b92).

## View Database Schema as Graph

Allows you to generate a DGML graph of your database schema, and display in the Visual Studio DGML viewer.

## Known issues

The option 'Use table and columns names directly from database' does not work with column names - EF Core issue [#9820](https://github.com/aspnet/EntityFrameworkCore/issues/9820) - will be fixed in EF Core version 2.1

