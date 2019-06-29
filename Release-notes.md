[Daily build](http://vsixgallery.com/extensions/f4c4712c-ceae-4803-8e52-0e2049d5de9f/extension.vsix)

# 2.2.xx (latest daily)

**New features**

* Added Generation of Typescript Entities with Handlebars Templates (thanks @tonysneed )

**Improvements**

**Bug fixes**

# 2.2.63 (June 16, 2019)

**New features**

* Added support for reverse engineering of a MySQL database
* Added support for modelling and migrations for EF Core 2.2.4
* Proper implementation of Modeling and Migrations for .NET Core (dotnet exec launch)
* Add Reverse Engineer support for SQL Server Geography column

**Improvements**

* Remove design time dependency on Blend
* Model options and Migrations dialog refactored to MVVM
* Update to Npgsql ADO.NET client version 4.0.6
* Use better pluralizer (potentially breaking change)

**Bug fixes**

* Fixed issue where newly added Server Explorer connection was not displayed in the dropdown (Reverse Engineering)
* Fix hang in link from About dialog
* Fix VS 2019 compat issue

# 2.2.12 (Feb 11, 2019)

**Bug fixes**

* rowversion columns were not generated correctly when reverse engineering from a SSDT project



