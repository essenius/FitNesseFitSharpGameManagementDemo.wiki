## Life Span of Script Fixture Instances 
Usually, every time you declare a new script table on a page, a new instance of a fixture is created, and the scope of the test gets set to that instance.  Here is an example to show that. First the fixture: 

```c#
namespace TestSlim
{
    public class MemoObject
    {
        public MemoObject(string data) => Data = data;
        public MemoObject() => Data = string.Empty;
        public string Data { get; set; }
        public int Id => GetHashCode();
    }
}
```
Our test page looks as follows: 
```
!|script|memo object|C3PO|
|check  |data       |C3PO|
|$id=   |id              |

!|script |memo object|
|check   |data |     |
|check   |id   |!=$id|
```
