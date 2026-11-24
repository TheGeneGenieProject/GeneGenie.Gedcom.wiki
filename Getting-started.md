This page shows the basic operations: loading a tree, checking it loaded, finding people in it, adding a person and saving it again. The [sample project](https://github.com/TheGeneGenieProject/GeneGenie.Gedcom/tree/main/GeneGenie.Gedcom.Sample) does the same steps as a small console app.

Install the library from [NuGet](https://www.nuget.org/packages/GeneGenie.Gedcom) with `dotnet add package GeneGenie.Gedcom`. The examples use these namespaces:

```csharp
using GeneGenie.Gedcom;
using GeneGenie.Gedcom.Enums;
using GeneGenie.Gedcom.Parser;
```

# Loading a tree

`GedcomRecordReader.CreateReader` reads a file into memory. Other overloads, and the non-static methods, let you give extra settings such as the file's encoding.

```csharp
var reader = GedcomRecordReader.CreateReader("family.ged");
```

The reader is forgiving of files that break the GEDCOM specification, but it can still fail, for example when the file can't be opened. Check the error state before using the tree:

```csharp
if (reader.Parser.ErrorState != GedcomErrorState.NoError)
{
    Console.WriteLine($"Could not read the file: {reader.Parser.ErrorState}.");
    return;
}

var db = reader.Database;
```

# Querying the tree

The database holds the people, families and other records from the file, so you can query them with LINQ:

```csharp
Console.WriteLine($"Found {db.Individuals.Count} people and {db.Families.Count} families.");

var washingtons = db.Individuals
    .Where(i => i.Names.Any(n => n.Surname == "Washington"))
    .ToList();

foreach (var person in washingtons)
{
    Console.WriteLine(person.GetName().Name);
}
```

`GetName()` returns the person's preferred name.

# Adding a person

Each record takes the database in its constructor and adds itself to it. A new person starts with one name, so set its parts rather than adding another:

```csharp
var person = new GedcomIndividualRecord(db);

var name = person.Names[0];
name.Given = "Michael";
name.Surname = "Mouse";
name.Nick = "Mickey";

var birthDate = new GedcomDate(db);
birthDate.ParseDateString("24 Jan 1933");
person.Events.Add(new GedcomIndividualEvent
{
    Database = db,
    Date = birthDate,
    EventType = GedcomEventType.Birth,
});
```

To add families and children, see [Creating a GEDCOM file](Creating-a-GEDCOM-file).

# Saving the tree

`GedcomRecordWriter.OutputGedcom` writes the whole database as a GEDCOM 5.5.1 file:

```csharp
GedcomRecordWriter.OutputGedcom(db, "rewritten.ged");
```
