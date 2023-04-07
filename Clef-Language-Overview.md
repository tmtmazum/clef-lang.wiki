# About
Clef is a programming language ecosystem for modern systems development. It constitutes of two sub-languages:
- clef-serial
  - Serialization language used in the clef build system, clef package manager, clef ui framework and clef-rt serialization module
- clef-rt
  - Runtime language

## Clef-Serial

The following is an example of the clef-serial language being used to define the build rules for a project
```
(package #clef-framework

(target #cleflib type:static-lib
  source:[cleflib/*.cpp cleflib/*.hpp]
)

(target #clefx type:executable
  source:[clefx/*.cpp clefx/*.hpp]
  depends:[cleflib]
)
)
```

This is defined with the following schema:
```
(schema target name:<any-string> type:<one-of(executable, static-lib, dynamic-lib)>
  source:<array-of(any-string)>)

(schema package children:<array-of(any-of(target))>)
```
Here's an example of the same serialization language used to define a UI rig for a web app:

```
(page #main title:main-page
  (center margin-left:20px margin-right:20px
    (stack-vertical
      (image #banner src:"file/banner.jpg")
      (stack-horizontal #nav-bar
        (button #home-btn text:"Home" background-color:red highlight-color:pink on-hover:"highlight-background(#home-btn)" on-click:"click-home")
        (button text:"Services" background-color:red highlight-color:pink on-click:"click-services")
        (button text:"About Us" background-color:red highlight-color:pink on-click:"click-about-us")
      (text-box #content-text on-load:"load-content(#content-text)")
  )
)
```

## Clef-rt -- Guiding Principles
Clef is a C-like language with an emphasis on the following principles:
- easy/fast to write in
- clean and readable
- easily extensible
- safe
- efficient and practical

## Clef Lib Format
Clef static libs are archives with the following structure:
- meta.clefsl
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