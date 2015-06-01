There are many possible ways to map models.

###Interface

    interface IUser
    {
      string Name { get; set; }
    }

    var user = realm.CreateObject<IUser>();
    user.Name = "John";

This is a nice solution, but it requires a generated class that implements the given interface. This would be possible with code generation but alas, Xamarin.iOS does not allow dynamic code generation (see [limitations](http://developer.xamarin.com/guides/ios/advanced_topics/limitations/)), and there are no obvious build-time code generation choices that won't seem alien to the average user.

###Property-class

    class User
    {
      Property<string> Name;
    }

    var user = realm.CreateObject<User>();
    user.Name = "John";

This solution requires an implementation of Property<> that knows its own column name and at the same time provides a conversion operator (to enable user.Name = "John"). 

