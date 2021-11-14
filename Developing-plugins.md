Developing plugins is pretty simple!

# Getting started

To create a plugin project, follow these steps:

1. Create a project using `cargo new --lib <proj_name>`
2. Add this part:
```toml
[lib]
crate-type = ["cdylib"]
```
to Cargo.toml, to compile to a dynamic lib

3. Add `kumitateru_pdk` dependency, recommended to use the latest version

And to the code part!:

4. Clear lib.rs and add this function:
```rust
#[no_mangle]
pub extern "C" fn activate() -> kumitateru_pdk::PluginConfig {
    return kumitateru_pdk::PluginConfig {
        name: "Sample".to_string(),
        version: "0.1.0".to_string(),
        author: "ggoraa".to_string(),
        subscriptions: vec![]
    }
}
```

As an entry point to the plugin, which activates the thing.

Now, let's talk about the `PluginConfig` struct

## PluginConfig

`PluginConfig` is a struct, which any plugin should return on activation. Documentation on each field can be seen [here](https://docs.rs/kumitateru_pdk/0.5.0/kumitateru_pdk/struct.PluginConfig.html).

# Bundling a **Kumitateru Plugin Bundle**

A plugin bundle is basically a `.zip` file, which content structure is:
```
plugin.kpb
├── darwin.dylib
├── win.dll
├── linux.so
└── manifest.toml
```

`darwin.dylib` is a macOS distribution of a plugin, `linux.so` is a Linux distribution, and `win.dll` is a Windows one.
The `manifest.toml` is a manifest, that describes a plugin. Contains name, version, and author.

More documentation will be available later