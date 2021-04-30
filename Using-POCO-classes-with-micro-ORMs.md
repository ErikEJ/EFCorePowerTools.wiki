Since the EF Core providers supply structured metadata about tables, views and relationships, the same information that is used to generate a DbContext and entity classes can also be used to generate simple POCO classes for use with micro ORMs like RepoDB and Dapper, etc.

## Workflow
Follow [the guidelines here](https://github.com/ErikEJ/EFCorePowerTools/wiki/Reverse-Engineering#reverse-engineer---workflow) for connecting to your data source and selecting objects (tables and views) to be included in code generation.

Then focus on the options highlighted below:

![](https://raw.githubusercontent.com/ErikEJ/EFCorePowerTools/master/img/efcpoco.png)

## Advanced Options

Take advantage of the following advanced options when generating POCO classes:

![](https://github.com/ErikEJ/EFCorePowerTools/blob/master/img/efcreveng4.png)

* Experimental support for nullable reference types, use `"UseNullableReferences": true` in efpt.config.json to enable this
* To generate entity classes without constructor (so you can manage all constructors in a partial class), add `"UseNoConstructor": true` to efpt.config.json
* To generate entity classes without navigations & constructor (for 'pure' POCO classes), add `"UseNoNavigations": true` to efpt.config.json

