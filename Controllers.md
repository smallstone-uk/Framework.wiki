## Introduction
Controllers are used to handle requests by the user. The controller can interact with models and return views. While this could be done using individual files, such as those commonly used in AJAX requests, it is a lot tidier and requires less work to use controllers.

## Creating a Controller
All controllers are kept in `App\Controllers` and are `.cfc` files. The name of a controller should typically describe the main model it interacts with, eg. `PhotoController` or `UserController`.

This is the boilerplate for a controller. Notice it extends `App.Framework.Controller` - while you only get one method from that extension, it is necessary.

```cfc
component extends = "App.Framework.Controller"
{
    
}

```

## Controller Methods
You can write whatever you want in the controller itself. For example if you have an AJAX request that will reload a user's profile page, you could have a method named `showUserProfile`.

```cfc
component extends = "App.Framework.Controller"
{
    public any function showUserProfile(any args)
    {
        return view('user-profile', {
            'user' = new App.User(args.user_id);
        });
    }
}
```

## Routing to Controllers
There is a simple way to route a request to a controller. It's rudimentary, but convenient when doing a lot of AJAX requests.

```cfc
route('UserController', 'showUserProfile');
// Transforms into...
// {domain}/App/Framework/Request.cfm?controller=UserController&method=showUserProfile
```

Putting this into practice with a jQuery AJAX request...

```js
$.ajax({
    type: 'POST',
    url: '#route("UserController", "showUserProfile")#',
    data: {'user_id': 454},
    success: function(data) {
        $('some-element').html(data);
    }
});
```