There are many possible ways to map models.

###Interface with dynamically generated class

    interface IUser
    {
      string Name { get; set; }
    }

    var user = realm.CreateObject<IUser>();
    user.Name = "John";

This is a nice solution, but it requires a generated class that implements the given interface. This would be possible with code generation but alas, Xamarin.iOS does not allow dynamic code generation (see [limitations](http://developer.xamarin.com/guides/ios/advanced_topics/limitations/)). It might be possible with build-time code generation using Fody, but the solution has another problem: Java developers request that they can treat their objects as much as POJO's as possible, adding validation to properties etc. In order to achieve this, it's probably better to work with classes rather than plain interfaces.

###Property-class

    class User
    {
      Property<string> Name;
    }

    var user = realm.CreateObject<User>();
    user.Name = "John";

This solution requires an implementation of Property<> that knows its own column name and at the same time provides a conversion operator (to enable user.Name = "John"). In C#, you could make = and == act like on plain properties/fields, but you cannot reflect on the outer scope (i.e. User) and therefor, you cannot know what the name of the property is. This means that you would have to specify the realm-mapping somewhere with a string, which is something we want to avoid. It would be possible to trace through the callstack to perform reflection on the owner, but that would be extremely expensive in terms of performance.


###Interface with build-time generated class

This solution would work like the one shown above with dynamically generated classes. The difference being that the class is generated during build. This is possible using [Fody](https://github.com/Fody/Fody), and would satisfy most of our criteria. However, the class solution will probably be most preferable.


###Classes extended at build-time

    [Realm.Object]
    public class Person
    {
        private string FirstName { get; set; }
        private string LastName { get; set; }

        public string FullName      // Implicit Realm.Ignore because it's not an auto-propery
        {
            get
            {
                return FirstName + " " + LastName;
            }

            set
            {
                var parts = value.Split(" ");
                FirstName = parts[0];
                LastName = parts[parts.Length - 1];
            }
        }

        [Realm.Ignore]
        public bool IsOnline { get; set; }
    }


