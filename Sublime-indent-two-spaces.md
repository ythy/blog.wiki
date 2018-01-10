If you want it for all files, go to Preferences -> Settings - Default/User. But as several comments below indicate, Syntax Specific settings can limit it to just the languages you choose.  

To limit this configuration to Ruby files, first open up a Ruby file in the editor, and then go to Preferences -> Set> Syntax Specific -> User. This should open a settings window named Ruby.sublime-settings  

Save these settings:
```
{
  "tab_size": 2,
  "translate_tabs_to_spaces": true,
  "detect_indentation": false
}
```

Repeat for any other syntax types by opening a file of that type and going back to the preferences to open the correct preferences file for that syntax.
 