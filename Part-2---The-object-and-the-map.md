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

Layers stand's for default layer of object, x and y for coordinates, char for icon representing object, and color. Then we need to initialize player as Object. Put `player = &Object{0, windowSizeX / 2, windowSizeY / 2, "@", "white"} at the end of init function.

It was easy, now it's time for write methods to handle that struct. Methods are functions with *receiver* where receiver is struct type. They looks like `func (receiverName receiverType) function_name()`. 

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

We are defining type of struct we are going to use with specific method, then we can change its properties by calling generic name that is specified as receiver.  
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

Flow of this program is simple. BearLib console refreshes itself at start of every turn, then app waits for player's action. After receiving input, key is considered for loop breaking and moving character, then objects are re-drawing on their new coordinates.

At the end, add `player.draw()` on the end of init file.

### Few words about pointers  
`second draft`  

What the pointer, `*` and `&` mean? It can be confusing at start, especially that python doesn't have pointers.  
In Go, arguments are passing by value, ie value is copied into function and *base variable* remains unchanged by default. For example, if x == 5, zero-ing it by `make_it_zero(x)` won't affect original x. To do this, you need to use pointer - reference to location in memory where value is stored. Using pointers requires use of `*` and `&` symbols. Covering basics only:  
`var a *int` means that variable a is a pointer to a integer values;  
`b := &a` means that c gets the memory address of value b.  
It's rare case that variable is needed sometimes as value and sometimes as pointer. It's why we defined player as `*Object` and initialized by `&Object{}` - thank to that manner of declaring, we won't need to tinker with `*` and `&` all the time.

[Code for part 2 - generalizing](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/02a/main.go)

# The map

*Work in progress...*