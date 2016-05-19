In c# 

```c#
    public class Group
    {
        public string code { get; set; }
        public string title { get; set; }
    }

    public class User
    {
        public string firstName { get; set; }
        public string lastName { get; set; }
        public int age { get; set; }
        public List<Group> groups;
    }

    public static class Samples
    {
        public void Test()
        {
            var user = new User
            {
                firstName = "John",
                lastName = "Doe",
                age = 40,
                groups = new List<Group>() { 
                    new Group{code = "admin", title = "Administrators"},
                    new Group{code = "guest", title = "Guests"}
                }
            };

        }
    }
```

In Javascript: 

```javascript
var user = { 
  firstName: "John", 
  lastName: "Doe", 
  age: 40, 
  groups: [
    {code: "admin", title: "Administrators"}, 
    {code: "guest", title: "Guests"}
  ]
}
```

[Back to Home](./)