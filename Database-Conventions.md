Here's the conventions that data.io recommends when working with row-based data / databases:

# Naming Guidelines
General: use only **singular nouns** in **pascal-case** that are **valid C# identifiers**, ideally conforming to [C# style guide](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
* Good examples: `GameData`, `NPC`, `InventoryItem`, `SpellBookPage`, `UserAccountLog`
* Bad examples: `DATA for my game`, `world-wide`, `BusinessesSuccess%`, `peoples`, `2022data`, `I%$#§!hateSQL`, `UserAccount_Log`

Tables/Columns:
* **PRIMARY KEY** column is named **Id**
* **FOREIGN KEY** columns are named **{ForeignTableName}Id** (example: "SpellBookPageId")
* JOIN Tables (many-to-many): have exactly two columns, both being FOREIGN KEY 
 * => in C# these FKs will each become a List<ForeignTableName> in their respective foreign table's classes

# C# Usage Guidelines
## Options for schema-generated C# classes:
  1. Extend generated classes with "partial" keyword in separate files.
  2. Subclass generated classes. Access DB column data via public properties or protected fields.
  3. Aggregate generated classes, ie for MonoBehaviour simply add a field with generated type and get an instance via static methods in generated DB class.
  * Note: All these options allow for updates of the generated scripts without losing any of your work.
## C# classes generating the DB schema:
