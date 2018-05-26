Useful design-time DbContext features, added to the Visual Studio Solution Explorer context menu.

[Watch demo on Channel 9](https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Entity-Framework-Power-Tools)

[Download from Visual Studio MarketPlace](https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools)

[Download daily build](http://vsixgallery.com/extensions/f4c4712c-ceae-4803-8e52-0e2049d5de9f/extension.vsix)

![pt](https://github.com/ErikEJ/EFCorePowerTools/blob/master/img/efcreveng0.png)
      
## Reverse Engineer - Generate POCO classes, derived DbContext and mapping for an existing database

EF Core allows you to use the `Scaffold-DbContext` or the `dotnet ef dbcontext scaffold` commands to reverse engineer a database and create entity and DbContext classes for your database tables.

This approach has a number of disadvantages, however:
- You must add design time components to your project, that you can easily end up deploying to production, thus increasing your app footprint (size) for no reason
- It is not easy to specify which tables to scaffold, and there is no easy way to generate only entity (POCO) or DbContext classes.

In addition, the reverse engineering offered in EF Core Power Tools has a number of additional options, not available from the command line.

### Reverse Engineer - workflow

Right click a project in Solution Explorer, select "EF Core Power Tools" - "Reverse Engineer" (if the menu does not appear, please let me know your project type)

Connect to a SQL Server, SQLite, Postgres or SQL Server Compact database, a SQL Server Database project or a .dacpac file:

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efreveng1.png)

To use SQLite, install the SQLite ADO.NET provider as described [here](https://github.com/ErikEJ/SqlCeToolbox/wiki/EF6-workflow-with-SQLite-DDEX-provider#install-sqlite-in-gac)

To use SQL Server Compact 4.0, install [the 4.0 SP1 runtime](http://www.microsoft.com/en-us/download/details.aspx?id=30709)

To use Postgres, install [the Npgsql PostgreSQL Integration](https://marketplace.visualstudio.com/items?itemName=RojanskyS.NpgsqlPostgreSQLIntegration)

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng1.png)

Then you can choose which tables to include in your model, and you can save or load the list of tables from a text file. If you are adding or removing tables make sure to select **all** the tables that you want to be part of your DbContext in this dialog.

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng2.png)

In the second dialog, you can choose 

**DbContext class and namespace**

* the name of the DbContext class
* the namespace to be used
* optional subfolder path in the project (for example Model)

**What to generate**

* whether to generate both DbContext and entity (POCO) classes, or just one or the other

**Naming of POCO classes/DbSet**

* pluralize or singularize generated names (POCO class names singular and DbSet names plural)
* use table and column names from the database
* replace Id in properties with ID

**Other options** 

* to use DataAnnotation attributes rather than the fluent API (as much as possible)
* Customize code using Handlebars templates
* to not include the current connection string in the generated code
* optionally add the relevant EF Core packages to the project

Click OK, and C# code with the desired options will be generated in the current project. In addition, a file name efpt.reveng.config.json will be added to the project - this will allow the tool to load the same settings next time you run reverse engineering.

**Customize code using Handlebars**

If you choose "Customize code using Handlebars templates" the tool will add a CodeTemplates folder to your project, that contains CSharpDbContext and CSharpEntityType folders with Handlebars templates, and tool will use them to generate customizable context and entity classes.

For example, there is a Properties.hbs template in CSharpEntityType/Partials that you can customize to use List<T> instead of ICollection<T>:
`public List<{{nav-property-type}}> {{nav-property-name}} { get; set; }`

Likewise, you can also customize other aspects of the class, such as imports or the constructor, or you can inherit from a particular base class. This feature is based on the  [EntityFrameworkCore.Scaffolding.Handlebars](https://github.com/TrackableEntities/EntityFrameworkCore.Scaffolding.Handlebars) project from [Tony Sneed](https://github.com/tonysneed) 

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

