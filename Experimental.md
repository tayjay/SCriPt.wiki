While everything in this plugin is in testing at the moment, the following are *extra* experimental.

## Pastebin
Using this global function will allow you to execute scripts from pastebin files.

```lua
Pastebin('XXXXXXXX')
```

Just that alone in a .lua file in whichever folder you'd like it to run from will pull the script from pastebin and execute it on your server.

There are some limitations. 
- The config option "allow_pastebin" must be manually set to true.
- System access and sandboxing levels must be at or below default options. Limited | SoftSandbox respectively.

These limitations are to help prevent abuse of the feature. Pastebins can change and people may not read what is in them. If you need to run a script with higher access levels, you can always copy the script from pastebin and run it directly.