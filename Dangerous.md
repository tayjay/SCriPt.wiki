## Warning

The docs you are about to read can be considered dangerous to your system. Only ever run code if you trust that the source is safe.
This code will not be executed if the required config options are not set to allow it. The default state has them disabled for your safety.

## So why is this so danagerous?

Enabling the features below will allow a legitimate administrator to access system libraries in Lua.
This means they can read and write files on the server, and execute system commands. This is a very powerful feature that should only be enabled if you trust the people who wrote the scripts you are running.

Legitimate uses could include:
- Executing system commands upon certain events in-game
- Saving/Loading persistent data in system files
- Dynamically updating configuration files
- Dynamically add missed class references to Scripts

Enabling `full_access` also:
- Allows `Admin.RACommand` / `Admin.RACommandAs` to run RemoteAdmin commands (these are blocked otherwise). `Admin.RACommand` runs as the server console; `Admin.RACommandAs` runs as the supplied player. `Admin.LACommand` and `Server.RunCommand` also require `full_access`.
- Removes the guard on `SCriPt.RegisterType` / `SCriPt.AddStaticGlobal`. While sandboxed, those refuse to register core framework and host infrastructure types (`System.*`, `mscorlib`, `Microsoft.*`, `Mono.*`) blocking direct registration of `System.IO`, reflection, process, or networking APIs. With full access, any type can be registered.

Each of these can easily be abused.

**You have been warned!**

## Enabling the features

| Config Option | Description                                                                                  | Default   | Options |
|---------------|----------------------------------------------------------------------------------------------|-----------| ------- |
| `full_access` | Enables full access to the system libraries. This includes `io`, `os` and parts of the `debug` library. | `false`   | `true/false` |

> The `Http` helper is controlled **separately** by the `http_enabled` option (and the `http_allowed_hosts` allowlist), so scripts can make outbound web requests without being granted full filesystem/OS access. See [HTTP Requests](https://github.com/tayjay/SCriPt/wiki/Http-Requests).

## Examples

If you have enabled the `full_access` config option, you can use the following examples to see what is possible.
```lua
-- This script will write a file to the server's filesystem
local file = io.open("test.txt", "w")
file:write("Hello, World!")
file:close()
```


```lua
-- This script will execute a system command
os.execute("echo Hello, World!")
```


```lua
-- This script will read a file from the server's filesystem
local file = io.open("test.txt", "r")
local contents = file:read("*a")
file:close()
print(contents)
```


```lua
-- This script will read an environment variable
local env = os.getenv("PATH")
print(env)
```

## Conclusion

If you are going to enable these features, make sure you trust the people who are writing the scripts you are running. If you don't trust them, don't enable these features. If you do trust them, make sure you have a good backup of your server before enabling these features. If you don't, you could lose everything.

This plugin was built on the idea to give admins more control over how their game server runs. 

_With great power comes great responsibility._