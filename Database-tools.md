The database tools are a set of tools to enhance your development experience with databases in Visual Studio.

Right click a project in Solution Explorer and select a tool:

## Data API Builder Scaffold (preview)

This feature allows you to generate a .cmd file to run the [Data API Builder](https://learn.microsoft.com/azure/data-api-builder/overview) `dab` CLI tool to quickly configure a CRUD Web API with REST and GraphQL endpoints. Read more in [my blog post](https://erikej.github.io/dotnet/sqlserver/powertools/2024/08/05/powertools-dab.html)

## Visualize Database Model

Allows you to visualize the schema of the chosen database. Requires the Visual Studio `DGML viewer` component (not available for ARM64)

## Generate ER Diagram

Generate a [Mermaid ER diagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) of your database. Requires the [Mermaid editor extension](https://marketplace.visualstudio.com/items?itemName=NeVeS.MermaidEditorForVisualStudio)

Right click a database connection in Server Explorer and select a tool:

## Analyze database (experimental)

Runs T-SQL static code analysis against your SQL Server / Azure SQL database, and displays the results in html format. If you want to add this to a database project during build, follow the guide in [my blog post](https://erikej.github.io/dacfx/codeanalysis/sqlserver/2024/04/02/dacfx-codeanalysis.html). Thanks to the [SqlServer.Rules project](https://github.com/tcartwright/SqlServer.Rules) for sharing the building blocks for this feature.

## Generate ER Diagram

Generate a [Mermaid ER diagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) of your database. Requires the [Mermaid editor extension](https://marketplace.visualstudio.com/items?itemName=NeVeS.MermaidEditorForVisualStudio)
