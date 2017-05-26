## Introduction
To "migrate" means to move something from one place to another. Migrating database tables is useful for version control and also in local development environments. If you're working from a local database and you want to copy your database changes to another server, then migrations will make that a lot easier.

## How it works
Migrations are tracked in batches. If you run 5 "migrations", they will all be on the same batch. If you then reverse, all migrations in that batch will have their `down()` method called.

Each migration file will have an `up()` and `down()` method. The `up()` method will be called upon running the migration. The `down()` method will be called upon reversing the migration.

## Creating a table
The example below creates a user table in the `up()` method, and deletes it in the `down()` method.
```cfc
component
{
    public void function up()
    {
        var table = schema('users');
        table.increments('id');
        table.timestamps();
        table.string('username');
        table.string('email');
        table.create();
    }

    public void function down()
    {
        schema('users').drop();
    }
}
```

## Updating a table
Updating a table is as simple as creating one. The example below will drop the email column and add a summary column instead.
```cfc
component
{
    public void function up()
    {
        var table = schema('users');
        table.dropColumn('email');
        table.longText('summary').nullable();
        table.update();
    }

    public void function down()
    {
        var table = schema('users');
        table.dropColumn('summary');
        table.string('email');
        table.update();
    }
}
```

## Foreign Keys
Foreign keys can be added when either creating or updating a table. The example below creates a foreign key constraint between a user and album.

```cfc
album.foreign('user_id').references('users', 'id').onDelete('cascade');
```

When a user record in table `users` is deleted, the corresponding album records will "cascade" (delete). You can also drop foreign key constraints by calling `album.dropForeign('user_id')`.

## Migration Utility
You can use the migration utility by going to `/App/Framework/MigrationUtility.cfm`. It's the only way to run/reverse migrations. If an error occurs in the process, it will be logged to `Database\Logs` and will be shown on the page.

You can also create a migration template file from here. Enter the summary of what the migration does, eg. `create_users_table`. This will then make a file in `Database\Migrations` called `{timestamp}_{name}.cfc` with the boilerplate component setup.

![](http://i.imgur.com/qzSSQIy.png)