
# tlcconfig.lua

This document attempts to outline every configuration option that can be in a `tlcconfig.lua`

## project

### deps
```lua
project "deps" {
   -- ...
}
```
Takes an array of strings to get the dependencies of the project. `teal-cli` uses this to pull type definitions and later will maybe integrate with luarocks.

## build

### options
```lua
build "options" {
   source_dir = "src",
   build_dir = "build",
   object_dir = ".obj",

   include = {},
   exclude = {},
}
```
takes a map of `{string:string|{string}}` consisting of:
 - `source_dir: string`: where source files are searched for
 - `build_dir: string`: where generated files end up
 - `object_dir: string`: where intermediary object files are stored
 - `include: {string}`: an array of patterns to indicate what files are included
 - `exclude: {string}`: an array of patterns to indicate what files are excluded

### flags
```lua
build "flags" {
   "keep_going"
}
```
### cmodule
```lua
build "cmodule" {
   name = "my_module",
   include = {},
   exclude = {},
}
```
takes a map of `{string:string|{string}}` consisting of:
 - `name: string`: the name of the .so or .dll file to be compiled
 - `include: {string}`: an array of patterns to indicate what files are included
 - `exclude: {string}`: an array of patterns to indicate what files are excluded
