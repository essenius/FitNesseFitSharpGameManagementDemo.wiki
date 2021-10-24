The Table table is probably the most flexible one of all. It works together with a fixture that accepts an arbitrary table and returns a table of results. Let’s show a simple example. Under GameManagementSuite, we create a new page OverviewPage with content:

```
| table:overview |
```

Save it, and make it a test page (`Tools>Properties`, Page type `Test`, Save Properties). This table definition expects a fixture with the name `Overview`. Such a fixture needs to implement a method `DoTable` that takes a list of lists of strings (rows of columns of text) and returns a similar table. 

Let’s create that fixture. In the GameManagementFixtures project, create a new class Overview:

```C#
using System.Collections.Generic;

namespace GameManagementFixtures
{
    using TableList = List<List<string>>;

    public class Overview
    {
        Public static TableList DoTable(TableList table) => new TableList
        {
            new List<string>{ "report:Number of players", 
                              "pass:" + StaticGame.Players.Count }
        };
    }
}
```

The fixture simply reports back how many players there are, but it can become as complex as you want to make it. The only requirement is that the table returned is at least the size of the table that went in.

![Table Table](images/TableTable.png "Table Table")

The [FitNesse Table Table documentation on the wiki](http://fitnesse.org/FitNesse.FullReferenceGuide.UserGuide.WritingAcceptanceTests.SliM.TableTable)  contains a demo that checks the validity of a scoring table for bowling. This uses Java based fixtures, but you could translate that quite easily to C#.
