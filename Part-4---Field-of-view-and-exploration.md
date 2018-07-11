# Part 4 - Field-of-view and exploration
`first draft`  
## Field of View (FOV) and exploration
`first draft`  
FOV is really important element of roguelike mechanics. It helps with building atmosphere, adds tactics depth, and let player explore terra incognita. 

This time I need to break *sameness* principle. Roguebasin tutorial uses libtcod built-in FOV algorithms. So, we need to code it on our own.

At first, add new colours to BLT palette: `colorLightWall = #826E32` and `colorLightGround = #C8B432`.  
To make exploration possible, add new `explored` boolean to `Tile` struct and make it false by default at start of `makeMap`.  
Then add essential constants for fov algorithm: `fovRays = 360`, `fovLength = 5`, `fovStep = 3`. We will use [simple raycasting algorithm](http://www.roguebasin.com/index.php?title=Raycasting_in_python). It will casts fovRays rays from source (ie player) to tiles in fovLength range. To make algorithm faster, will skip some rays using fovStep value. Ray will lighten (and make visible / explored) every visited tile, and will break on walls and other objects that have `blocksSight` flag set to `true`. Direction of ray is calculated using sinus and cosinus table (`sin(x / (180 / pi))` and `sin(x / (180 / pi))`). These arrays should be constants, but as mutable it's necessary to declare them as variables.

As you see, we will use floats for casting rays, and it will be necessary to convert them to the integers (to get map coordinates). Simple int(value) won't work well due the nature of default rounding of floats: it just dicards digits, so int(1.99) returns 1. It means that we need to write own rounding functions. First one, for rounding integers:

```go  
func round64(value, rounding float64, places int) float64 {  
    /* Function round64 rounds float64 values (value) to specified
       number of digits (places) using given point-of-rounding-up (rounding).*/
    pow := math.Pow(10, float64(places))  
    digit := pow * value  
    _, div := math.Modf(digit)  
    var round float64  
    if value > 0 {
        if div >= rounding {
            round = math.Ceil(digit)  
        } else {  
            round = math.Floor(digit)  
    } else {  
        if div > rounding {  
            round = math.Floor(digit)  
        } else {  
            round = math.Ceil(digit)  
        }  
    }  
    return round / pow  
}  
```

A bit verbose, but simple algorithm. To be honest, I copied it from [golang playground](https://play.golang.org/p/KNhgeuU5sT). `math.Pow` is power function that returns `x**y`, `math.Modf` returns integer and fractional float that sum to passed argument, `math.Ceil` rounds up and `math.Floor` rounds down. Using that algorithm, we'll need to specify value that we want to round, rounding breakpoint, and the number of decimal places. 

To make calling rounding easier, we can write simple `round64ToInt` function

```go  
func round64ToInt(value float64) int {  
    /* Function round64ToInt gets float64 value, uses round64 function,
       then returns new value converted to integer.*/
    a := round64(value, 0.5, 0)  
    return int(a)  
```

that gets our float value, uses round64 function without decimal places, then returns that rounded value as integer.

Now we can write two main functions: `castRays` for, well, casting rays and mark map cells as explored tiles, and `isInFOV` that will check if specified tiles and / or objects are present in our field of view.

`castRays` cast rays from player through tiles in `fovLength` radius. Makes every visited cell explored and breaks on blocked cells:

```go  
func castRays() {  
    /* Function castRays is simple raycasting function for turning tiles to explored.
       It casts (fovRays / fovStep) rays (bigger fovStep means faster but
       more error-prone raycasting) from player to coordinates in fovLength range.
       Source of algorithm:
       http://www.roguebasin.com/index.php?title=Raycasting_in_python [20170712]*/ 
    for i := 0; i < fovRays; i += fovStep {  
        rayX := sinBase[i]  
        rayY := cosBase[i]  
        x := float64(player.x)  
        y := float64(player.y)  
        board[round64ToInt(x)][round64ToInt(y)].explored = true  
        for j := 0; j < fovLength; j++ {  
            x -= rayX  
            y -= rayY  
            if x < 0 || y < 0 || x > windowSizeX-1 || y > windowSizeY-1 {  
                break  
            }  
            bx, by := round64ToInt(x), round64ToInt(y)  
            board[bx][by].explored = true  
            if board[bx][by].blocked {  
                break  
            }  
        }  
    }  
}  
```

`isInFOV` gets target coordinates and checks if this map cell is present in source field of view:  

```go  
func isInFOV(sx, sy, tx, ty int) bool {  
    /* Function isInFOV checks if target (tx, ty) is in fov of source (sx, sy).
       Returns true if tx, ty == sx, sy; otherwise, it casts (fovRays / fovStep)
       rays (bigger fovStep means faster but more error-prone algorithm)
       from source to tiles in fovLength range; stops if cell is blocked.
       Source of algorithm:
       http://www.roguebasin.com/index.php?title=Raycasting_in_python [20170712].*/
    if sx == tx && sy == ty {  
        return true  
    }  
    for i := 0; i < fovRays; i += fovStep {  
        rayX := sinBase[i]  
        rayY := cosBase[i]  
        x := float64(sx)  
        y := float64(sy)  
        for j := 0; j < fovLength; j++ {  
            x -= rayX  
            y -= rayY  
            if x < 0 || y < 0 || x > windowSizeX-1 || y > windowSizeY-1 {  
                break  
            }  
            bx, by := round64ToInt(x), round64ToInt(y)  
            if bx == tx && by == ty {  
                return true  
            }  
            if board[bx][by].blocked {  
                break  
            }  
        }  
    }  
}  
```

At the end, we need to update `renderAll` to use our FOV algorithms. It should start by casting rays. Then add `if isInFOV(player.x, player.y, x, y)` conditional before checking for blocked tiles, and update `if board[x][y].blocked` conditional to use new colours for light walls and light ground. Then update drawing - it should draw only these objects that are present in player's fov.  
Whole function should looks like this:

```go  
func renderAll() {  
    /* Function renderAll handles display.
       Clears all layers of blt console, initializes raycasting,
       and sets current layer to the bottom one;
       draws floors and walls with regard to board[x][y] *Tile, then
       use (obj *Object) draw() method with list of game objects.*/  
    blt.Clear()
    castRays()  
    blt.Layer(0)
    for y := 0; y < mapSizeY; y++ {  
        for x := 0; x < mapSizeX; x++ {  
            if board[x][y].explored == true {  
                if isInFOV(player.x, player.y, x, y) {  
                    if board[x][y].blocked == true {  
                        txt := "[color=colorLightWall]#"  
                        blt.Print(x, y, txt)  
                    } else {  
                        txt := "[color=colorLightGround]."  
                        blt.Print(x, y, txt)  
                    }  
             } else {  
                 if board[x][y].blocked == true {  
                     txt := "[color=colorDarkWall]#"  
                     blt.Print(x, y, txt)  
                 } else {  
                     txt := "[color=colorDarkGround]."  
                     blt.Print(x, y, txt)  
                 }  
            }  
        }  
    }  
    for j := 0; j < len(objects); j++ {  
        n := objects[i]  
        if isInFOV(player.x, player.y, n.x, n.y) {  
            n.draw()  
        }  
    }  
}  
```

Simple raycasting is fast enough to not bother with fovRecompute global variable that original tutorial uses.

[Code for part 4 - Field-of-view and exploration](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/04/main.go)  


TODO: check grammar.