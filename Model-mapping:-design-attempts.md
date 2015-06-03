There are many possible ways to map models.

###Interface with dynamically generated class

    interface IUser
    {
      string Name { get; set; }
    }

    var user = realm.CreateObject<IUser>();
    user.Name = "John";

This is a nice solution, but it requires a generated class that implements the given interface. This would be possible with code generation but alas, Xamarin.iOS does not allow dynamic code generation (see [limitations](http://developer.xamarin.com/guides/ios/advanced_topics/limitations/)).

###Property-class

    class User
    {
      Property<string> Name;
    }

    var user = realm.CreateObject<User>();
    user.Name = "John";

This solution requires an implementation of Property<> that knows its own column name and at the same time provides a conversion operator (to enable user.Name = "John"). 

###Interface with build-time generated class

This solution would work like the one shown above with dynamically generated classes. The difference being that the class is generated during build. I am currently experimenting to see if I can make [Fody](https://github.com/Fody/Fody) do this in a way that satisfies all of our criteria.