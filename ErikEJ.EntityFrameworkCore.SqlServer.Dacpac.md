# Sample usage

`dotnet ef dbcontext scaffold ..\Db.dacpac ErikEJ.EntityFrameworkCore.SqlServer.Dacpac`

## Current conventions

Use the -t parameter(s) to specify individual tables in this format: [dbo].[MyTable]

## Known issues

If you would like to scaffold a seperate schema with Data Annotations, use the [workaround desscribed here](https://github.com/ErikEJ/EFCorePowerTools/issues/435#issuecomment-666305362)

