Here's the conventions that data.io recommends when working with row-based data / databases. 

The whole idea of applying conventions to make working with data(bases) easier for game development comes from:

* my background as a game developer, specifically being a database designer/programmer/expert for the AAA games I worked on, and learning that we used maybe 10% of the functionality of MySQL but we still had to fight and hassle with all the things it brings to the table to support ENTERPRISE BUSINESS REQUIREMENTS that game developers simply don't have (unless of course you run an MMO ...)
* my experiences with Hibernate, which was said to make things simpler and more reliable but was also required you to understand how it forms queries to avoid performance bottlenecks, besides being a MAJOR headache with a really, really steep learning curve ([not unlike Houdini](https://forums.odforce.net/uploads/monthly_2018_10/download_20181011_122039.jpg.8c332e92ad50ea000d18fb25b40c9c77.jpg))
* even SQLite-net still requires you to attribute fields to tell it "which is what" even though it can be implied from its use
* SQLite-net is extremely reflection-heavy and has issues on restricted platforms such as UWP and iOS, and requires properly choosing the storage location on other platforms
* SQLite database files in my tests were twice as big (!) as the same data stored as JSON (single-line), with JSON even compressing better than SQLite, thus making it the preferred format for transmitting it to/from remote locations
* but most of all: the Ruby on Rails doctrine, as in: [Convention over Configuration](https://rubyonrails.org/doctrine#:~:text=such%20going%20forward.-,Convention%20over%20Configuration,in%20areas%20that%20really%20matter.)

# Database Naming Guidelines
General: use only **singular nouns** in **pascal-case** that are **valid C# identifiers** for Database (file), Table and Column names. Best to conform to [C# style guide](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions). Here's an [excellent article about database naming conventions](https://stackoverflow.com/a/4703155).
* Good examples: `GameData`, `Npc`, `InventoryItem`, `SpellBookPage`, `UserAccountLog`
* Bad examples: `DATA for my game`, `NPCs`, `Inventory-Item`, `BusinessesSuccess%`, `_peoples`, `2022data`, `I%$#§!hateSQL`

Tables/Columns:
* **PRIMARY KEY** column is named **Id** (configurable, since it's hotly debated)
* **FOREIGN KEY** columns are named **{ForeignTableName}Id** (example: "SpellBookPageId")
* **Many-to-Many** Junction/Association/Join/XRef/... table setup:
  * has two columns, both form a PRIMARY KEY CONSTRAINT, each is a FOREIGN KEY to another table (either the same or two separate tables)
  * => in C# these FKs will each become a `List<ForeignTableName>` in their respective foreign table's classes, and no class is generated for the junction table itself since junctions don't need a C# representation other than the two Lists "pointing to each other's types"

# Generating SQL from CSharp Scripts

It is worth mentioning that all of the design guidelines work both ways, ie the SQL generation from scripts adheres to the conventions below.

Generating SQL from C# adheres to these rules:
* `namespace` is the database name
* classes in the namespace are table records, or additional database & table classes for accessing data hierarchically
 * filtering of records vs table/database classes currently occurs by suffix, other means will surface eventually
* record classes generate tables of the same name, with their fields converted into columns
* the Id column is implicitly generated - it is also possible to use string for identifiers (very useful for localizing strings etc)
* each field's type in a record class is converted to a column with a compatible SQL data type (ie byte[] => BLOB, string => TEXT, long => BIGINT)
 * order of columns is unspecified, since there is no defined order of fields in C# reflection - probably adding a [ColumnOrder] attribute
* a field referencing another table class in the same namespace forms a one-to-many relation 
 * example: 
 * `private Inventory _inventory` in `Item` class will become a `FOREIGN KEY InventoryId REFERENCES Inventory (Id)` column in table `Item`
 * Note: a field of type `List<Item>` can optionally be added on the `Inventory` class to complete the one-to-many association
* two tables T1 and T2, each having a field of either type `List<T1>` and `List<T2>` form a many-to-many relationship
 * in SQL this creates a junction (associative, join, xref, ..) table which contains only two columns forming a PRIMARY KEY CONSTRAINT and both being FOREIGN KEY to the respective table's Id columns

# C# Usage Guidelines
## Options for schema-generated C# classes:
Note: All these options allow for updates of the generated scripts without losing any of your work.

 1. Extend generated classes in separate files by using the "partial" keyword.
  * Pro: safe & easy way to keep custom & generated code separate
  * Con: if you plan on exporting C# as SQL schema from partial classes then all additional fields in your partial class must be attributed with a [NonSQLizable] attribute
 2. Aggregate generated classes, ie for MonoBehaviour simply add a field with generated type and get an instance via static methods in generated DB 
  * Pro: it's good practice anyway as it keeps data and logic separate, and data is still visible/editable in Inspector
  * Con: you get to type a little more, like `_npcData.Name` and you have to get that reference as in `_npcData = MyDatabase.GetNpc(_npcIdentifier);`
 3. Subclass generated classes => ??
  * under investigation since the issue is: if the record class can have subclasses, the subclass should be instantiated instead and there can only be one to avoid ambiguity and the type for all the fields needs to change too
  * Pro: (preliminary) you can access all record fields in a subclass
  * Con: (preliminary) must only derive ONE subclass from each record class

# Supported Data Types
- All simple value types (bool, byte, short, int, long, float, double, char, ..)
- Other types: string, byte[] (blob), types of other record classes (ie `NonPlayerCharacter`)
- Pending support for Unity value types (ie Vector3)
