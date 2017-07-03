# Part 2 - The object and the map  

## Generalizing
`second draft`  
We have small, working prototype already. Although, all data is stored in global variables for now - it isn't sign of good design. For example, it would be really hard to track all variables like health, experience points, etc. for every monster on map. We need to organize data in better way.

Go let us use structs. Struct is form of template to organize data. Every struct have collection of fields that can store different data types. If you have some OOP background you could think about structs as light classes.

So, let's definite our first struct!

    type Object struct {
        layer int
        x, y  int
        char  string
        color string
    }

Layers stands for default layer of object, x and y for coordinates, char for icon representing object, and color. Then we need to initialize player as Object. Put `player = &Object{0, windowSizeX / 2, windowSizeY / 2, "@", "white"}` at the end of init function.

It was easy, now it's time for write methods to handle that struct. Methods are functions with *receiver* where receiver is struct type. They looks like `func (receiverName receiverType) functionName()`. 

    func (obj *Object) move(dx, dy int) {  
        /*move is method for handling objects movement;  
        it receives pointer to object, and adds arguments to object values*/  
        obj.x += dx  
        obj.y += dy  
    }  
    
    func (obj *Object) draw() {  
        /*draw is method that draws Objects in position on specified layer*/  
        blt.Layer(layer)  
        ch := "[color=" + obj.color + "]" + obj.char
        blt.Print(obj.x, obj.y, ch)
    }  
    
    func (obj *Object) clear() {  
        /*clear is method that clears area starting from coords on specific layer*/  
        blt.Layer(layer)  
        blt.ClearArea(x, y, w, h)

We are defining type of struct we are going to use with specific method, then we can change its properties by calling receiver name.  
These methods can be called alongside existing strings. For example, `player.move(-1, 0)` would change player's coordinates in the same way as old `playerX--` inside handleKeys. So, let's adapt `handleKeys` to new method.

    func handleKeys(key int) {
        /*Function handleKeys allows to control player character  
        by reading input from main loop*/  
        if key == blt.TK_UP {  
            player.move(0, -1)  
        } else if key == blt.TK_DOWN {  
            player.move(0, 1)  
        } else if key == blt.TK_LEFT {  
            player.move(-1, 0)  
        } else if key == blt.TK_RIGHT {  
            player.move(1, 0)  
        }  
    }

Due structure of that program, it's necessary to store list of objects. To do so, declare global variable `objects []*Object`. [] is slice, ie dynamic array, like python's lists. Than add previously initialized `player` to newly created slice by `objects = append(objects, player)`.

Then we need to update our main loop. Variables `playerX`, `playerY` and function `printPlayer` won't be needed anymore, so you can remove them all. Instead, program will clear and draw characters using methods by iterating through objects list.

    func loopOver() {  
        /*Function loopOver is main loop of the game*/  
        for {  
            blt.Refresh()  
            key := blt.Read()  
            for i := 0; i < len(objects); i++ {  
                n := objects[i]  
                n.clear()  
            }  
            if key == blt.TK_CLOSE || key == blt.TK_ESCAPE {  
                break  
            } else {  
                handleKeys(key)  
            }  
            for j := 0; j < len(objects); j++ {  
                n := objects[j]  
                n.draw()  
            }  
        }  
    }

Go use `&&` and `||` as logical opearators instead of Python's `and` and `or` keywords.  
Flow of this program is simple. BearLib console refreshes itself at start of every turn, then app waits for player's action. After receiving input, key is considered for loop breaking or moving character, then objects are re-drawing on their new coordinates.

We can also make NPC, in the same way as player, but change glyph color to yellow. Also, would be nice if player would be drawn over npc if they collides, so change player.layer to 1.

At the end, add `player.draw()` and `npc.draw()` on the end of init file.

### Few words about pointers  
`second draft`  

What the pointer, `*` and `&` mean? It can be confusing at start, especially that python doesn't have pointers.  
In Go, arguments are passing by value, ie value is copied into function and *base variable* remains unchanged by default. For example, if x == 5, zero-ing it by `makeItZero(x)` won't affect original x. To do this, you need to use pointer - reference to location in memory where value is stored. Using pointers requires use of `*` and `&` symbols. Covering basics only:  
`var a *int` means that variable a is a pointer to a integer values;  
`b := &a` means that b gets the memory address of value a.  
It's rare case that variable is needed sometimes as value and sometimes as pointer. It's why we defined player as `*Object` and initialized by `&Object{}` - thank to that manner of declaring, we won't need to tinker with `*` and `&` all the time.

[Code for part 2 - generalizing](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/02a/main.go)

## The map
`first draft`  
We have player structure already, and good core for creating other objects. It's time to work on the map generation. One of the easiest way to store map data is to create 2d array / slice of `*Tile`.  
But at start, we should adjust size of window - small values worked great for BearLib checking, but dungeon could be bigger. So, change windowSizeX to 80 and windowSizeY to 50, then add mapSizeX and mapSizeY. Map will be a bit smaller than screen to provide room for UI. Also, you can change font size to fit window to your screen resolution.

    windowSizeX = 80  
    windowSizeY = 50  
    mapSizeX    = windowSizeX  
    mapSizeY    = windowSizeY - 5

According to python's tutorial, next step is about defining colours. But we won't declare it as constants. Instead, we'll use `blt.Set` to add new palette: `blt.Set("palette: colorDarkWall = #000064, colorDarkGround = #323296")`. Add it to the init function. Now you can use that colours by `[color=color_name]` flag, in the same way as in `draw` method.

Next thing to do is to declare `Tile` struct. It's very similar to `Object` struct and fullfils similar role: it would store data of specific map cell.  

    type Tile struct {  
        blocked      bool  
        blocks_sight bool  
    }

For now we will add only two fields. `blocked` stands for cells that blocks movement (like walls) and `blocks_sight` means that cell will block player's field of view - but this one irrelevant for now.  

Map generation will be stored in one function, called `makeMap`. We'll store that array globally as `board`. Go doesn't support [list comprehensions](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions), so we need to create slice of empty slices   

    func makeMap() {  
        /*Function makeMap creates dungeon map by  
        creating empty 2d array then filling it by Tiles*/  
        newMap := make([][]*Tile, mapSizeX)  
        for i := range newMap {  
            newMap[i] = make([]*Tile, mapSizeY)  
        }

then iterate through it and fill every slice by `Tile`.

        for x := 0; x < mapSizeX; x++ {  
            for y := 0; y < mapSizeY; y++ {  
                if y == 0 || y == mapSizeY-1 || x == 0 || x == mapSizeX-1 {  
                    newMap[x][y] = &Tile{true, true}  
                } else {  
                    newMap[x][y] = &Tile{false, false}  
                }  
            }  
        }

Conditional creates *frame* made of walls around the map by adding *Tile that have `blocked` and `blocks_sight` set to true. As you see, accessing specific tile is easy to do by `[x][y]`, where x, y are column and row of map.

Now we need to draw Tiles on the screen. Number of things to draw will increment with time so it makes sense to create separate `renderAll` function.

    func renderAll() {  
        /*Function renderAll handles display;  
        draws floors and walls with regard to board[x][y] *Tile, then  
        use (obj *Object) draw() method with list of game objects*/   
        for y := 0; y < mapSizeY; y++ {  
            for x:= 0; x < mapSizeX; x++ {    
                if board[x][y].blocked == true {  
                    txt := "[color=colorDarkWall]#"  
                    blt.Print(x, y, txt)  
                } else {  
                    txt := "[color=colorDarkGround]."  
                    blt.Print(x, y, txt)  
                }  
            }
        }
        for j := 0; j < len(objects); j++ {  
            n := objects[j]  
            n.draw()  
    }

As explained in comment, `renderAll` starts by iterating through whole map, then checks if specific tile is blocked or not. Blocked tiles are drawn as # (so, walls) and not blocked as . (floor). After that, our old drawing code from main loop is included. Then we need to replace main loop drawing by `renderAll`.

Personally, I don't like how original tutorial's renderAll works, especially these hardcoded hashes and dots, so probably I'll change it in future by drawing Tile.char - but not now, due to *sameness* principle of my write-ups.

Next we need to tweak `move` method because player should not be able to walk over blocked cells. Simple add check for blocked field on cell intended to pass:

    func (obj *Object) move(dx, dy int) {  
        /* move is method for handling objects movement;  
        it receives pointer to object, then checks cell for blocked field,  
        and adds arguments to object values if tile is passable*/  
        if board[obj.x+dx][obj.y+dy].blocked == false {  
            obj.x += dx  
            obj.y += dy  
        }  
    }

At the end, call makeMap before main loop.

[Code for part 2 - the map](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/02b/main.go)