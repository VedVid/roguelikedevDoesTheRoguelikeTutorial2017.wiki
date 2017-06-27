# Part 1 - Graphics
`first draft`
## Showing the @ on screen
`first draft`  
We initialized BearLibTerminal and main loop in previous part already. 

Now, we are going to show **@** on the screen.

Basics of Print function are very straightforward - we are specifying where BearLib should start printing by x, y coords, then add text. In that case, we are printing only one character. `blt.Print(windowSizeX/2, windowSizeY/2, "@")` will display '@' at the center of screen. It should replace our old, dummy `Hello, r/roguelikedev!` text.

## Moving around
`first draft`
It's a game, so we are going to add some sort of interactions. At start - player movement. 

We need to track player's position on the board. To do that, we'll use global variables.

    var (  
        playerX = windowSizeX / 2  
        playerY = windowSizeY / 2
    )

In the previous part we were using short variable notation, ie `foo := bar`, but it's allowed for local variables only. In other cases, you need to use standard, *long* syntax:  
`var name type initializer`.  
Keyword `var` starts declaration, next we have name of variable, its type, then starting value. Initializer is not required; `Type` can be omitted if initializer is present.

We will need to handle player's controls.  

    func handleKeys(key int) {
        /*Function handleKeys allows to control player character  
        by reading input from main loop*/  
        if key == blt.TK_UP {
            playerY--  
        } else if key == blt.TK_DOWN {  
            playerY++    
        } else if key == blt.TK_LEFT {  
            playerX--  
        } else if key == blt.TK_RIGHT {  
            playerX++  

We are reading input in my loop already (by `key := blt.Read()`) so we are passing that as argument. Keycodes are integers in BearLib. That function change global coordinates playerY and playerX.  
In Python, changing coords looks like `playerx += 1` by Go supports short notation for in- and decrementing values by 1.

*Showing @ at the screen* also was dummy, to be honest. We'll need more elaborate function for player drawing. So, let's remove `blt.Print` from main loop.  
Then write new `printPlayer` function:

    func printPlayer() {
        /*Function printPlayer clears old player position  
        then prints player symbol on new corrds*/  
        blt.Layer(0)  
        blt.ClearArea(0, 0, windowSizeX, windowSizeY)  
        blt.Print(playerX, playerY, "@")  
    }

As I wrote earlier, BearLibTerminal works with Layers. It means that we could group some objects (symbols, etc.) **#TODO: group into what?** and handle them separately. For example, Clear will clear all layers, but ClearArea only the current one.  
So, printPlayer sets current layer to 0, clear whole screen, then prints player character on specific cell.

Put `printPlayer` into main loop:  

    func loopOver() {
        /*Function loopOver is main loop of the game*/
        for {
            printPlayer() 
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

`loopOver` reads input, checks for closing application (Escape key, and closing button in window's bar), then, if possible, passes key to handleKeys function and prints player on its new position. We also put printPlayer before first Refresh. Without that call, player wouldn't drawn before first move.

Complete python tutorial adds code for switching fullscreen, but it's supported by BearLibTerminal natively. 

[Complete code for part 1](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/tree/week_2_-_part_1_-_graphics)