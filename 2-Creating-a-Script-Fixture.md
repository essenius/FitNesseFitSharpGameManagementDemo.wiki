Create a new solution with a C# .NET 5.0 class library named ```GameManagementFixtures```. Since the script was called player management driver, we need to call the fixture ```PlayerManagementDriver```. So, for starters, we will create a class ```PlayerManagementDriver``` with method ```AddPlayerWithSkill```. 

```
using System.Collections.Generic;
using System.Linq;

namespace GameManagementFixtures
{
    public class PlayerManagementDriver
    {
        public static bool AddPlayerWithSkill(string playerName, string skillLevel) => true;
    }
}
```
This is the simplest implementation that compiles and communicates well with FitNesse. Of course, it doesn’t do anything yet. We’re just making sure that the setup works. 

To make sure that FitNesse can find the fixture assembly, create a file ```config.xml``` with the following content in project ```GameManagementFixtures```, and make it copy to the output directory on build.

```
<?xml version="1.0" encoding="utf-8" ?>
<suiteConfig>
  <ApplicationUnderTest>
    <AddAssembly>GameManagementFixtures.dll</AddAssembly>
    <AddNamespace>GameManagementFixtures</AddNamespace>
  </ApplicationUnderTest>
  <Settings>
    <Runner>fitSharp.Slim.Service.Runner</Runner>
  </Settings>
</suiteConfig>
```

If you have FitNesse running, stop it by pressing Ctrl-C in its command window. Then change the current directory to the build output folder of the C# solution, and restart FitNesse:
```
cd /D C:\Data\FitNesseDemo\GameManagement\GameManagementFixtures\bin\debug\net5.0
java -jar c:\Apps\FitNesse\fitnesse-standalone.jar -d C:\Data\FitNesseDemo
```
Run the test by entering http://localhost:8080/GameManagementTest?test in a browser. If all goes well, you will see the following as the first few lines:
![Script Run 1](images/ScriptRun1.png "First test run with Script table")
