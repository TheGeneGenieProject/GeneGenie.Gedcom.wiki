The library doesn't work out relationships itself, but it gives you what you need to do it. This page shows how to find how two people are related, for example "first cousin once removed" (asked in issue #167).

# How it works

Each person's `ChildIn` links lead to the families they're a child in, and each family's `Husband` and `Wife` are the parents. Walking up from both people to their nearest shared ancestor tells you how many generations each person is below that ancestor, and those two numbers indicate the relationship.

# The code

```csharp
// Every ancestor of a person, with how many generations back they are (the person themself is 0).
static Dictionary<string, int> Ancestors(GedcomDatabase database, GedcomIndividualRecord person)
{
    var found = new Dictionary<string, int> { [person.XRefID] = 0 };
    var queue = new Queue<GedcomIndividualRecord>([person]);

    while (queue.Count > 0)
    {
        var current = queue.Dequeue();

        foreach (var link in current.ChildIn)
        {
            if (database[link.Family] is not GedcomFamilyRecord family)
            {
                continue;
            }

            foreach (var parentId in new[] { family.Husband, family.Wife })
            {
                if (!string.IsNullOrEmpty(parentId)
                    && !found.ContainsKey(parentId)
                    && database[parentId] is GedcomIndividualRecord parent)
                {
                    found[parentId] = found[current.XRefID] + 1;
                    queue.Enqueue(parent);
                }
            }
        }
    }

    return found;
}

// How many generations each person is from their nearest common ancestor, or null if they have none.
static (int FromFirst, int FromSecond)? Generations(GedcomDatabase database, GedcomIndividualRecord first, GedcomIndividualRecord second)
{
    var firstAncestors = Ancestors(database, first);
    var secondAncestors = Ancestors(database, second);

    return firstAncestors.Keys
        .Intersect(secondAncestors.Keys)
        .Select(id => ((int FromFirst, int FromSecond)?)(firstAncestors[id], secondAncestors[id]))
        .OrderBy(pair => pair.Value.FromFirst + pair.Value.FromSecond)
        .FirstOrDefault();
}
```

# Reading the result

`Generations` gives two numbers: how many generations each person is below the nearest ancestor they share. Read them in order, first person then second:

| Result | The first person is the second person's… |
|---|---|
| `(0, 1)` | parent |
| `(0, 2)` | grandparent (each extra generation adds a "great") |
| `(1, 0)` | child |
| `(1, 1)` | brother or sister |
| `(1, 2)` | aunt or uncle |
| `(1, 3)` | great-aunt or great-uncle |
| `(2, 1)` | niece or nephew |
| `(2, 2)` | first cousin |
| `(2, 3)` or `(3, 2)` | first cousin once removed |
| `(3, 3)` | second cousin |

When both numbers are 2 or more, they're cousins: the smaller number minus one says which cousin (first, second, third…), and the difference between the numbers says how many times removed. A result of `null` means the file shows no ancestor they share.

# Limits

- This only covers blood relationships. For "married to" relationships, look at each person's `SpouseIn` families as well.
- It doesn't tell half from full brothers and sisters.
- It finds the nearest shared ancestor. In trees where people are related in more than one way, other routes are ignored.
