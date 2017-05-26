## Introduction
Object-Relational Mapping (ORM) is a technique that lets you query and manipulate data from a database using an object-oriented paradigm.

The example below is a standard template to make a model of a table called `tblUsers`. The actual model name is the name of the file itself. The same name should be used in `variables.model`. **All model files are kept in the `App\` directory.**
```cfc
//--- App\User.cfc
component extends = "Framework.Model"
{
    variables.table = "tblUsers";
    variables.model = "User";
}
```

From this template you can use all of the built-in model functions. Dump out `new App.User()` and open the methods structure to see all available methods and their descriptions.

The example below will loop all users and output each of their names.
```cfml
<cfset allUsers = new App.User().all()>

<cfloop array="#allUsers#" index="user">
    <cfoutput>
        <span>#user.name#</span>
        <br />
    </cfoutput>
</cfloop>
```

## Relationships
For binding tables together you can use the relationship methods.

### One-to-One
The example below will return the portfolio model associated with the given user. We pass in an ID to `App.User()` which will find that record and set it up in the model. The `hasOne` method will find the `App.Portfolio` model linking from `id` (in `App.User`) to `user_id` (in `App.Portfolio`).
```cfc
new App.User(1234).hasOne('Portfolio', 'id', 'user_id');
```

Because of the object-orientated design, you can use these methods on any model object; which means you can do things like this:
```cfml
<cfset allUsers = new App.User().all()>

<cfloop array="#allUsers#" index="user">
    <cfset portfolio = user.hasOne('Portfolio', 'id', 'user_id')>
    <cfoutput>
        <span>#user.name# has a portfolio called #portfolio.name#</span>
        <br />
    </cfoutput>
</cfloop>
```


### One-to-Many
Simple as a one-to-one relationship, except it returns an array of models. The example below defines a function in the `App\User.cfc` to get an array of album models sorted by their creation date.
```cfc
//--- App\User.cfc
component extends = "Framework.Model"
{
    variables.table = "tblUsers";
    variables.model = "User";

    public array function getAlbums()
    {
        return this.hasMany('Album', 'id', 'user_id', 'created_at', 'desc');
    }
}
```

You can then use that function on any user model, such as `new App.User(1234).getAlbums()`.

### One-to-Many-to-One
This relationship is a bit more complicated, but its use is necessary when working with link tables. The example below will get an array of genre models for the given film model.
```cfc
new App.Film(454).hasManyToOne(
    'FilmGenre', 'id', 'film_id',
    'Genre', 'genre_id', 'id'
);
```

### One-to-One-Through-One
In rare cases you'll need to retrieve a model by going through a link table. Usually you'll do this with `hasManyToOne` as link tables are often used for one-to-many-to-one relationships. This is similar to that, however it's expecting a single record match in the link table. An example usage would be a photo album that can only have one photo, and that photo can be related to many albums.

```cfc
photo = new App.Album(454).hasOneThrough('Photo', 'AlbumPhoto', 'album_id', 'photo_id');
```

## Custom Queries
You can also run custom queries using shorthand syntax provided by the model framework. Here are some generic examples.
```cfc
new App.User().where('active', true).getArray();
new App.User().where('active', true).orderBy('created_at', 'desc').take(5).getArray();
new App.User().random().take(1).get();
```

## Creating and Updating Records
You can create/update records by doing the following. If you omit a column, the model framework will use the default value for that field instead. If no default is defined in the database, an exception will be thrown.

```cfc
//--- Creating new record
new App.User({
    'name' = 'New Name',
    'email' = 'example@example.com'
}).save();

// OR

user = new App.User();
user.name = 'New Name';
user.email = 'example@example.com';
user.save();

//--- Updating existing record
user = new App.User(454);
user.name = 'New Name';
user.save();
```

You can also pass a struct of data straight to the `save()` method. Internally it will loop the keys in the given struct and only update the model where the key exists. This method is perfect for saving records via form posts - as long as the form field names are the same as in the database table.

```cfc
new App.User(454).save({
    'name' = 'New Name',
    'email' = 'example@example.com'
});

// OR

new App.User(454).save(form);
```