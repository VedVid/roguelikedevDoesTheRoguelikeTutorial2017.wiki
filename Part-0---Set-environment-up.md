## Part 0 - Set environment up.

### You need some components to start. 

The first one is the [Go programming language](https://golang.org/). I will use version 1.8.3. The developers promise that they won't introduce compatibility breaking changes during Go 1 development, but they removed one package from the standard library recently, so if you use a later version just be careful. Go is available for Windows, Linux, OSX and FreeBSD. You need to have set some environmental variables: GOROOT (your main Go directory, usually set during installation process) and GOPATH (your workspace, you will need to set it manually). More detailed guide is provided on [official Go website](https://golang.org/doc/install#install).

The second is a modern C compiler. It's necessary because BearLibTerminal use CGO (a method of calling C code from Go). For Windows, there is a variety of compilers with their own quirks. [TDM-GCC](http://tdm-gcc.tdragon.net/download) is a safe bet. If you are on Linux, you probably have a modern GCC already installed.

The third is the [BearLibTerminal library](https://bitbucket.org/cfyzium/bearlibterminal). You'd need `BearLibTerminal.go` and `BearLibTerminal.h`. The latter is a C header needed by CGO. You will need the BearLibTerminal `go` and `h` files in your GOPATH, and the `.dll` and `.lib`, or `.dylib`, or `.so` (depending on OS) in the `lib` directory of your C compiler.

The architecture can be 32-bit or 64-bit, but it must be the same for all components.

### What's Different?

Well, it's easier to say what Python and Go have in common, because these languages are very different. With regards to the tutorial structure, the most important difference is about OOP. Python is a language that uses objects extensively, "everything is an object", and supports a large amount of OOP mechanics, like inheritance and polymorphism. Go has no classes, using interfaces and user-defined types instead.

Libtcod is a *full* roguelike toolkit. It provides display handling, FOV and pathfinding algorithms, etc. BearLibTerminal is only about the display, and handles it in a different manner; for example, there is native support for True / Open Type Fonts, while libtcod relies on bitmaps.

### Environment Check

It's time to check if we set up the environment properly.

You need a font file in a `media` directory. Start by creating an empty `main.go` file. Now, your root folder should looks like this (windows example):

```
   -base_directory
    |
    |-media
    | |-Lato-Heavy.ttf
    |
    |-BearTerminal.dll
    |-BearLibTerminal.lib
    |-main.go
```

Every Go file needs to start with the keyword `package`, and have a `main` function that is the starting place of the application's execution. It's possible to have an `init` function that runs before `main`, but that's optional.

BearLibTerminal needs to be initialized by Open console and Set properties. Syntax is a bit weird, because it uses strings for setting variables. The base variables of console are: width, height, window title, font, and font size.

So, we'll start with a basic skeleton file with a bearlibterminal window set:

```go
package main

import (
    "strconv"
    
    blt "bearlibterminal"
)

const (
    windowSizeX  = 30
    windowSizeY  = 15
    gameTitle    = "r/roguelikedev"
    baseFont     = "media/Lato-Heavy.ttf"
    baseFontSize = 20

func loopOver() {
    ...
}

func main() {
    /* Function main initializes main loop;
       when loop breaks, closes blt console.*/
    loopOver()
    blt.Close()
}

func init() {
    /* Function init is app initialization.
       Sets BearLibTerminal console properties.*/
    blt.Open() //open blt console
    //convert given ints into strings for blt
    sizeX, sizeY := strconv.Itoa(windowSizeX), strconv.Itoa(windowSizeY)
    //then set string values for blt functions
    size := "size=" + sizeX + "x" + sizeY
    title := "title='" + gameTitle + "'"
    window := "window: " + size + "," + title
    fontSize := "size=" + strconv.Itoa(baseFontSize)
    font := "font: " + baseFont + ", " + fontSize
    blt.Set(window + "; " + font)
    blt.Clear()
}
```

We'll add a dummy main loop later, first I'd like to describe the code above.

So, the code starts with a package name declaration. `main` is just the main file. Imports are grouped by type - the first one is a package from the standard library (`strconv` stands for string conversion), the second one is bearlibterminal renamed to `blt` for this file. I stored the blt console data as constants. BearLib uses strings for settings so I could declare windowSizeX as the string `"30"` instead of the int `30`, but I think that declaration is more readable.

I decided to use an `init` func to set up the blt console. First, we need to convert all variables into strings, as I wrote earlier. We are using `strconv.Itoa` for converting integers into strings. `:=` stands for short variable declaration. In that case, there is no type declaration. That syntax element is possible to use only in the scope of function. So, we are assigning characteristics for blt string syntax into local variables, then passing them into the blt.Set function. A full, hardcoded version of that Set would look like  `blt.Set("window: size=30x15, title='r/roguelikedev'; font: media/Lato-Heavy.ttf, size=20")`. As the last step of the `init` we are clearing the whole blt.Console, just to be sure.

BearLibTerminal use a system of Layers. `Clear()` flushes them all.

After the `init` function, `main` starts automatically. For now, it just starts a main loop, and when that loop breaks, it closes our BearLib console.

`loopOver`, ie main game loop, is really simple for now.

```go
func loopOver() {
    /* Function loopOver is main loop of the game.*/
    blt.Print(4, 7, "Hello, r/roguelikedev!")
    for {
        blt.Refresh()
        key := blt.Read()
        if key != blt.TK_CLOSE {
            continue
        } else {
            break
        }
    }
}
```

It begins by printing the text "Hello, r/roguelikedev!", then starts a potentially infinite loop. BearLibTerminal doesn't refresh its own console automatically, you need to call Refresh() every time when you want to do it. Next, we are checking for events. `:=` is short notation for declaring new variable. TK_CLOSE means triggering 'X' on the window bar. In that case, the loop breaks, and the `blt.Close` from `main` executes, closing the console.

#### Finishing Up

As you might notice, Go has its own quirks. For example, where are all the semicolons? They are hidden. It means that they are present for compiler, but you don't need to write them as an element of your code. Another small strange thing is the Go style guide. Everything is written as mixedCase (aka camelCase), even variables. But why is the first letter of a function name sometimes small and sometimes big? It's a matter of syntax: `fooBar` is private to that file, and `FooBar` is an exported function that is accessible from other files.

[Complete code for part 0](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/00/main.go)

`Thanks to @Lokathor for correcting my English.`