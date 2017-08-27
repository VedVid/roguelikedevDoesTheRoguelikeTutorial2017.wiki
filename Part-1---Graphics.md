# Part 1 - Graphics

## Showing the @ on screen 
We initialized BearLibTerminal and the main loop in a previous part already. 

Now, we are going to show an **@** on the screen.

The basics of the `Print` function are very straightforward - we are specifying where BearLib should start printing by (x,y) coordinates, then adding text to show. In this case, we are printing only one character. `blt.Print(windowSizeX/2, windowSizeY/2, "@")` will display '@' at the center of screen. It should replace our old, dummy `Hello, r/roguelikedev!` text.

## Moving around

It's a game, so we need to add some sort of interactions. At the start - player movement. 

It's necessary to track the player's position on the board. To do that, we'll use global variables.

```go
var (  
    playerX = windowSizeX / 2  
    playerY = windowSizeY / 2
)
```

In the previous part we were using short variable notation, ie `foo := bar`, but it's only allowed for local variables. Outside of a function scope, you need to use the standard, *long* syntax: `var name type initializer`.

The keyword `var` starts a declaration, followed by the name of a variable, its type, and starting value. An initializer is not required, and `Type` can be omitted if an initializer is present.

Handling player's controls is pretty easy:  

```go
func handleKeys(key int) {
    /* Function handleKeys allows to control player character
       by reading input from main loop.*/
    if key == blt.TK_UP {
        playerY--  
    } else if key == blt.TK_DOWN {  
        playerY++    
    } else if key == blt.TK_LEFT {  
        playerX--  
    } else if key == blt.TK_RIGHT {  
        playerX++  
```

The application is reading input in main loop already (by `key := blt.Read()`) so we are passing that as an argument. Keycodes are integers. That function changes the global coordinates `playerY` and `playerX`.

In Python, changing coordinates looks like `playerx += 1` but Go supports short notation for in- and decrementing values by 1.

*Showing @ at the screen* also was temporary. We'll need more elaborate function for player drawing. So, let's remove `blt.Print` from our main loop. Then write a new `printPlayer` function:
									  

```go
func printPlayer() {
    /* Function printPlayer clears old player position  
       then prints player symbol on new coords*/  
    blt.Layer(0)  
    blt.ClearArea(0, 0, windowSizeX, windowSizeY)  
    blt.Print(playerX, playerY, "@")  
}
```

As I wrote earlier, BearLibTerminal works with Layers. This means that we could group some objects (symbols, etc.) and handle them separately. For example, `Clear` cleans all layers, but `ClearArea` only the current one.

So, `printPlayer` sets the current layer to 0, clears the whole screen, then prints the player character on specific cell.

Put `printPlayer` into main loop:

```go
func loopOver() {
    /* Function loopOver is main loop of the game*/
    printPlayer()
    for {
        blt.Refresh()  
        key := blt.Read()  
        if key == blt.TK_Close || key == blt.TK_ESCAPE {  
            break  
        } else {  
            handleKeys(key)  
            printPlayer()  
        }  
    }  
}
```

`loopOver` reads input, checks for closing application (Escape key, and closing button in window's bar), then, if possible, passes the key to `handleKeys` and prints the player on its new position. We also put `printPlayer` once before the first `Refresh`. Without that call, the player wouldn't drawn before the first move.

Complete python tutorial adds code for switching fullscreen, but it's supported by BearLibTerminal natively. 

[Complete code for part 1](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/01/main.go)

`Thanks to @Lokathor for correcting my English.`