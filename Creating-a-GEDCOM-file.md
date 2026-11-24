This page shows how to build a GEDCOM file in code, and how to save part of an existing file. The examples are covered by the tests in `GeneGenie.Gedcom.Tests/GedcomNewDatabaseTest.cs`, so they stay in step with the library.

# Creating a new file

Create a `GedcomDatabase`, add people and families to it, then write it with `GedcomRecordWriter`. Each record takes the database in its constructor and adds itself to it, so there's no separate step to add records.

```csharp
var database = new GedcomDatabase();

var john = new GedcomIndividualRecord(database, "Smith");
john.Names[0].Given = "John";
john.Sex = GedcomSex.Male;

var mary = new GedcomIndividualRecord(database, "Smith");
mary.Names[0].Given = "Mary";
mary.Sex = GedcomSex.Female;

var family = new GedcomFamilyRecord(database, john, mary);

var ann = family.AddNewChild();
ann.Names[0].Given = "Ann";
ann.Sex = GedcomSex.Female;

GedcomRecordWriter.OutputGedcom(database, "smith-family.ged");
```

A few things to know:

- `new GedcomIndividualRecord(database, "Smith")` creates a person with the surname Smith and a given name of "unknown"; set `Names[0].Given` to replace it.
- `new GedcomFamilyRecord(database, john, mary)` links both people to the family as spouses. The first person becomes the husband, unless their sex is already set to female, in which case they become the wife. Set each person's sex before creating the family.
- `family.AddNewChild()` creates a child in the family, with the husband's surname, or the wife's if there is no husband.
- `OutputGedcom` also has an overload that writes to a `Stream`.

## The header

A database you create yourself has no header. When it's written, a default header is used, naming GeneGenie.Gedcom as the program that wrote the file. To describe your own program instead, give the database a header before writing it:

```csharp
_ = new GedcomHeader { ApplicationSystemId = "MyApp", ApplicationName = "My App", Database = database };
```

Setting `Database` attaches the header to the database; a database can only have one.

Versions released before this was fixed (issue #121) throw a `NullReferenceException` when writing a database without a header. Adding a header as above works in those versions too.

# Saving part of an existing file

To save one family, or any other part of a file, read the whole file, delete the people you don't want, and save what's left:

```csharp
var reader = GedcomRecordReader.CreateReader("family-tree.ged");
var database = reader.Database;

var john = database.Individuals.First(i => i.Names.First().Given == "John");
var family = (GedcomFamilyRecord)database[john.SpouseIn.First().Family];
var keep = new HashSet<string>(family.Children) { family.Husband, family.Wife };

foreach (var individual in database.Individuals.Where(i => !keep.Contains(i.XRefID)).ToList())
{
    individual.Delete();
}

GedcomRecordWriter.OutputGedcom(database, "one-family.ged");
```

`Delete()` tidies up after itself: it removes the person from their families, deletes families with nobody left in them, and deletes notes and sources that no remaining record uses. The saved file has no references to records that aren't in it.

The `.ToList()` is required because deleting changes `database.Individuals` while the loop runs.

## Don't move records between databases

It's tempting to create a new database and add records from another one with `newDatabase.Add(individual.XRefID, individual)` (issue #136). Avoid this for now:

- The record still points at its families, notes and sources by their IDs, but those records aren't copied, so the saved file refers to records that aren't in it.
- `Add` changes the record's `Database` to the new database, so the original database is changed as well.

Deleting what you don't want, as above, gives a consistent file.

# Record IDs

The reader gives every record a new ID (`XREF1`, `XREF2` and so on) rather than keeping the ones in the file, so a file you read and save will have different IDs from the original (see issue #75). Use the records themselves, or their names and dates, rather than relying on the original IDs.
