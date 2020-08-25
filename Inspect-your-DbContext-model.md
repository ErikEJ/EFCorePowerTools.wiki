## Add DbContext Model Graph

Adds a DGML graph of the DbContext(s) in you project, that allows you to inspect the relationships and properties on your DbContext Model.

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng3.png)

## View DbContext Model DDL SQL

Allows you to view the SQL CREATE script in order to create the current DbContext Model.

## Challenges

Since the tool needs to load the compiled .dll based on your project and instantiate your derived DbContext(s), there can be a number of challenges preventing/blocking this:


- You must be able to build the project 😄 
- The model inspection tool (an external process launched by Visual Studio) can be [blocked by a virus scanner or similar](https://github.com/ErikEJ/EFCorePowerTools/issues/363)
- The model inspection tool requires a compatible .NET Core runtime to be installed.
- Your DbContext must be configured with a specific provider, or you will get this [error](https://github.com/ErikEJ/EFCorePowerTools/issues/431): No database provider has been configured for this DbContext.
- Your DbContext must have a [parameterless constructor](https://github.com/ErikEJ/EFCorePowerTools/issues/343) (or make other designtime helpers available)
- Depending on your project structure and Nuget dependencies, the model inspection tool may not be able to find all required dependenices. For a potential workaround, see [this issue](https://github.com/ErikEJ/EFCorePowerTools/issues/451). This is something I [plan to improve.](https://github.com/ErikEJ/EFCorePowerTools/blob/master/src/GUI/EFCorePowerTools/Handlers/ProcessLauncher.cs#L104).
- If you cannot view the model graph, follow the advice [here](https://stackoverflow.com/questions/43405698/directed-graph-markup-language-no-longer-recognized-with-visual-studio-2017) to install the viewer.

## Working with .NET Standard 2.0 libraries

You cannot use the two features above with .NET Standard 2.0 libraries, as this project type does not produce any executable build output. 

The following workarounds are available:
- Target .NET Core 2.0 also:
    
`    <TargetFrameworks>netcoreapp2.0;netstandard2.0</TargetFrameworks>`

(Notice the added "s"!) - TargetFramework**s**

- Use the AsDgml() extension method described below.

## Add AsDgml() extension method

This menu item installs [a NuGet package](https://www.nuget.org/packages/ErikEJ.EntityFrameworkCore.DgmlBuilder/), that adds the AsDgml() extension method to any derived DbContext. 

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

