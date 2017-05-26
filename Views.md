## Introduction
Views are simply output content. They're the finished product that will be shown to the user. The way views work in this framework is very simple. It will define any arguments you pass in, and then `include` the given view file. It's a glorified `include` command. The one downside to this is it will generate a file per view, only temporary however. That's why there's a `Views\temp` folder.

## Creating a View
All views are kept in the `Views\` directory. They are expected to be a `.cfm` file. You can categorize views by folder and use slash/dot notation in the view method (as shown below).

```cfml
<!--- Views\page\subpage\index.cfm --->
<cfoutput>#page_title#</cfoutput>
```

You can call the above view by simply calling:

```cfc
view('page.subpage.index', {
    'page_title' = 'Page Title'
});
```

That will return the evaluated content of the file with the given arguments (defined in a struct).