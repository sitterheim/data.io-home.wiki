Here's the conventions that data.io recommends when working with row-based data / databases:

# Naming Guidelines
General: use only **singular nouns** in **pascal-case** that are **valid C# identifiers**, ideally conforming to [C# style guide](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
* Good examples: `GameData`, `Npc`, `InventoryItem`, `SpellBookPage`, `UserAccountLog`
* Bad examples: `DATA for my game`, `NPC`, `Inventory-Item`, `BusinessesSuccess%`, `peoples`, `2022data`, `I%$#§!hateSQL`, `UserAccount_Log`

Tables/Columns:
* **PRIMARY KEY** column is named **Id**
* **FOREIGN KEY** columns are named **{ForeignTableName}Id** (example: "SpellBookPageId")
* JOIN Tables (many-to-many): have exactly two columns, both being FOREIGN KEY 
 * => in C# these FKs will each become a `List<ForeignTableName>` in their respective foreign table's classes

# C# Usage Guidelines
## Options for schema-generated C# classes:
Note: All these options allow for updates of the generated scripts without losing any of your work.

 1. Extend generated classes in separate files by using the "partial" keyword.
 2. Aggregate generated classes, ie for MonoBehaviour simply add a field with generated type and get an instance via static methods in generated DB 
 3. Subclass generated classes => under investigation, may be unsuitable: base class can have multiple derived classes - instantiate which one?

## C# classes generating the DB schema:
- Generate DB schema from a namespace (namespace = database name). 
- All classes in namespace are tables except those that end in "Table" or "Database" or "Base" (common base classes)
- Table classes' fields define columns. Column order is undetermined (may introduce an attribute). 
- Primary Key **Id** integer column is implicit. Primary Key **IdString** is optional for use of string keys. 
- Additional PKs can be specified via fields prefixed with **Id**, either int or string.
- FOREIGN KEY relations are simply **ForeignTableClass** or **List<ForeignTableClass>**. JOIN tables will be generated automatically if a many-to-many relation is detected.

# Supported Data Types
- All simple value types (bool, byte, short, int, long, float, double, char, ..)
- Other types: string, byte[] (blob), `ForeignTableClass`
- Pending support for Unity value types (ie Vector3)
