The SQL Database Project tools are a set of tools to enhance your development experience with SQL Database Projects in Visual Studio. In addition to the traditional SQL Database Project _.sqlproj_ projects, also projects based on the [MSBuild.SDK.SqlProj](https://github.com/rr-wfm/MSBuild.Sdk.SqlProj) and the [Microsoft.Build.Sql](https://github.com/microsoft/DacFx) SDKs are supported.

Right click the SQL Database Project in Solution Explorer and select a tool:

## Data API Builder Scaffold (preview)

This feature allows you to generate a .cmd file to run the [Data API Builder](https://learn.microsoft.com/azure/data-api-builder/overview) `dab` CLI tool to quickly configure a CRUD Web API with REST and GraphQL endpoints. Read more in [my blog post](https://erikej.github.io/dotnet/sqlserver/powertools/2024/08/13/powertools-dab.html)

## Analyze (preview)

Runs T-SQL static code analysis against your database project, and displays the results in html format. If you want to add this to your database project during build, follow the guide in [my blog post](https://erikej.github.io/dacfx/codeanalysis/sqlserver/2024/04/02/dacfx-codeanalysis.html). Thanks to the [SqlServer.Rules project](https://github.com/tcartwright/SqlServer.Rules) for sharing the building blocks for this feature.

## Visualize Database Model

Allows you to visualize the schema of the chosen database project. Requires the Visual Studio DGML viewer component (not available for ARM64)

## ER Diagram

Generate a [Mermaid Entity Relationship diagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) of your database project. Requires the [Mermaid editor extension](https://marketplace.visualstudio.com/items?itemName=NeVeS.MermaidEditorForVisualStudio) in order to view the diagram in Visual Studio.
