## Guiding Principles
Clef is a C-like language with an emphasis on the following principles:
- easy/fast to write in
- clean and readable
- easily extensible
- safe
- efficient and practical

## Clef Lib Format
Clef static libs are archives with the following structure:
- meta.json
- one or more .defn files

`meta.json`:
- platforms supported with recipe
- versions packaged (can have as many parts as you want)
- dependency libs
- namespace name
- links to set of definition files

`{GUID}.defn` file:
- set of function definitions
  - each function has template arguments with trait requirements
- set of class/struct definitions