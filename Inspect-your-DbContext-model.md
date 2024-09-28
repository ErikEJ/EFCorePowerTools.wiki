## Add DbContext Model Graph

Adds a DGML graph of the DbContext(s) in you project, that allows you to inspect the relationships and properties on your DbContext Model.

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng3.png)

## Visualize Database Model

Allows you to visualize the schema of the chosen database. Requires the Visual Studio DGML viewer component (not available for ARM64)

## Generate ER Diagram

Right click a database connection in Server Explorer to generate an ER diagram of your database. Requires the [Mermaid editor extension](https://marketplace.visualstudio.com/items?itemName=NeVeS.MermaidEditorForVisualStudio)

## View DbContext Model DDL SQL

Allows you to view the SQL CREATE script in order to create the current DbContext Model.

## Challenges

Since the tool needs to load the compiled .dll based on your project and instantiate your derived DbContext(s), there can be a number of challenges preventing/blocking this:

- You must be able to build the project 😄 
- Make sure you have the correct **Startup project** set in Visual Studio (should be the web app or library project).
- Run the tool from a web app or library project.
- The model inspection tool (an external process launched by Visual Studio) can be [blocked by a virus scanner or similar](https://github.com/ErikEJ/EFCorePowerTools/issues/363)
- The model inspection tool requires a compatible .NET Core runtime to be installed.
- Your DbContext must be configured with a specific provider, or you will get this [error](https://github.com/ErikEJ/EFCorePowerTools/issues/431): No database provider has been configured for this DbContext.
- Your DbContext must have a [parameter less constructor, see sample](https://github.com/ErikEJ/EFCorePowerTools/issues/655#issuecomment-743778007) or make other design time helpers available.
- If you cannot view the model graph, follow the advice [here](https://stackoverflow.com/questions/43405698/directed-graph-markup-language-no-longer-recognized-with-visual-studio-2017) to install the viewer.

## Working with .NET Standard 2.0 libraries

See [this](https://learn.microsoft.com/en-us/ef/core/cli/dotnet#other-target-frameworks) or use the AsDgml() extension method described below.

## Add AsDgml() extension method

See [the dedicated readme](https://github.com/ErikEJ/EFCorePowerTools/blob/master/src/Packages/ErikEJ.EntityFrameworkCore.DgmlBuilder/readme.md)
