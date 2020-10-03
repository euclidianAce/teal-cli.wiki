# The Command Line Interface

## check
```
$ tlc check ...
```
Type check 1 or more files

### options

## gen
```
$ tlc gen ...
```
Compile 1 or more .tl files

### options

- `-o --output`: by default, `gen` puts the generated file in the current working directory, `-o` lets you specify what file path you want the output to have. Currently this is limited to one script at a time.

## run
```
$ tlc run ...
```
Execute a Teal script. The rest of the arguments are handled by the running script.

## build
```
$ tlc build
```
Build a project. What files are compiled is determined by a `tlcconfig.lua` at the root of the project.

### options
 - `-u --update-all`: by default, build will only compile files that it needs to, similar to GNU Make. This option forces build to recompile everything.
 - `-p --pretend --dry-run`: type check, but don't compile anything. Display what would be compiled.


