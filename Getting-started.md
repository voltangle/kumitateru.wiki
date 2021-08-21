Let's assume you already installed Kumitateru on your machine, and go right into the setup.

To create a Kumitateru project, you have two options:
1. Clone an existing project and remove everything from it to make it "bare-bones"
2. Make one from scratch

Here is a [reference repository](https://github.com/Wheellog/Companion.Garmin), where you can find a Kumitateru project. You can clone it and remove everything for the first option, or use it as a reference for the second option.

Note that there is also a command `kumitateru new`, which will call an experimental new project wizard. If it works, use it, if not, use options above

Anyway, you created your project, and want to use the system. That is simple!

# Understanding commands

This is the list of available commands in Kumitateru:
| Command | Arguments | About |
| ------- | --------- | ----- |
| `build` | `--target`, or `-t`: Specifies the build target | Builds an `.prg` file |
| `run` | `--target`, or `-t`: Specifies the run target | Runs the project in a simulator |
| `package` | None | Builds an `.iq` file for the ConnectIQ Store. |
| `new` | None | Starts a new project wizard. Note that it is currently non-functional |
| `clean` | None | Well, cleans the `build` directory. |

To each of them you can add a `--help` argument, which will display a help message for each of them.

So we understood all commands available in Kumitateru, let's jump into understanding config!

# Understanding config

Config is a `package.toml` file sitting in a root directory of the project. A sample one looks like this:

```toml
[package]
name_res = "@Strings.AppName"
icon_resource = "@Drawables.LauncherIcon"
main_class = "MyApp"
app_type = "watch-app"
package_type = "app"
min_sdk = "1.2.0"
target_sdk = "4.0.4"

[package_meta]
name = "AppName"
version = "1.0.0"
id = "uuid"
devices = [
    "fenix6xpro"
]
permissions = [
    "Communications"
]
languages = [
    "eng"
]
[build]
signing_key = "id_rsa_garmin.der"
type_check_level = 0
compiler_args = ""

[dependencies]
```

