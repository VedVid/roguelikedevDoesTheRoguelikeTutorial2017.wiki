# Part 5 - Preparing for combat  
`first draft`  
## Populating the dungeon  
`first draft`  
Now we can starting to work on something more interesting than usual technical stuff. Combat mechanics, monsters' design - it will be core of preparing game for combat. Although part 5 is just the small but necessary introduction for further steps.

We want to place monsters withing room borders (i.e. `*Rect`) at first. To do so we need to write special function `placeObjects`, and use new `maxMonsters` constant that will specify maximum number of monsters per room:

```go  
(...)  
maxMonsters = 3  
(...)  
func placeObjects(room *Rect) {  
    /* Function placeObjects places monsters within room borders;
       it gets random number of monsters to place, then for every monster:
       - draws x, y coordinates;
       - decides type of monster;
       - adds monster to objects slice.*/
    numMonsters := rand.Intn(maxMonsters + 1)  
    var monster *Object  
    for i := 0; i < numMonsters; i++ {  
        x := randIntRange(room.x+1, room.x+room.w)  
        y := randIntRange(room.y+1, room.y+room.h)  
        if rand.Intn(100+1) <= 80 {  
            monster = &Object{1, x, y, "o", "dark green"}  
        } else {  
            monster = &Object{1, x, y, "T", "darker green"}  
        }  
        objects = append(objects, monster)  
    }  
}  
```

Function `placeObjects` draws random number of monsters, in range 0 to 3, then creates objects: draws random x, y coordinates within room, then creates monster by calling creating new `&Object`; for now, it could be orc or troll. At the end, it adds new creature to slice of objects.

At the end, we need to change layer of player from 1 to 2 - for now it's only about safety, but we need to make it sure that player would be drawn above monsters, not under.

[Code for Part 5 - populating the dungeon](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/05a/main.go)

## Blocking objects  
`first draft`  
In the next step, we'll give objects new properties: `name string` and `blocks bool`. Update placeObjects and player initialization - creatures need to blocks movement. Also, you can replace player's x, y coordinates by neutral `0, 0` - it will be overwritten during creating map anyway.

Next we need to write testing function for blocked tiles. It will make working with map and objects much easier in the future.

```go  
func isBlocked(x, y int) bool {  
    /* Function isBlocked checks if map cell is blocked by wall or object.
       Returns true if cell's blocked field is set to true;
       iterates through objects slice and
       returns true if object's blocks field is set to true and its coordinates
       matches function arguments;
       otherwise, returns false.*/
    if board[x][y].blocked == true {  
        return true  
    }  
    for i := 0; i < len(objects); i++ {  
        obj := objects[i]  
        if obj.blocks == true && obj.x == x && obj.y == y {  
            return true  
        }  
    }  
    return false  
}  
```

Now, update `move` method by updating old board conditional to use new function: `if isBlocked(obj.x+dx, obj.y+dy) == false`. Also add `isBlocked` test before monsters' drawing inside `placeObjects` function - it will make sure that creatures won't overlap.

[Code for part 5 - blocking objects](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/05b/main.go)

## Game states  
`first draft`  
Aaaand we are again in the technical stuff. The main weakness of current input system is that all actions are handled in the same way; it would become problematic, for example for inventory menus implementation. So, we need to separate player actions and other input.

In contrast to original tutorial, I decided to use string values as constants. It's much less error-prone.

Begin with creating new variables: local `playerAction := "none"` at start of `loopOver` (before `for` loop) and global `gameState` that will initialize in `init()` as `playing` (`playing = "playing"` in constants).

We will handle closing game inside `handleKeys` function that will return string now:

```go  
const(  
(...)  
fovStep = 3  
  
playing = "playing"  
exit = "exit"  
takeTurn = "take-turn"  
didntTakeTurn = "didnt-take-turn"  
)  

(...)  
  
func handleKeys(key int) string {  
    /* Function handleKeys allows to control player character
       by reading input from main loop. If testing keys fail,
       returns didntTakeTurn; else moves player.*/ 
    if key == blt.TK_CLOSE || key == blt.TK_ESCAPE {  
        return exit  
    }  
    if gameState == playing {  
        if key == blt.TK_UP {  
            player.move(0, -1)  
        } else if key == blt.TK_DOWN {  
            player.move(0, 1)  
        } else if key == blt.TK_LEFT {  
            player.move(-1, 0)  
        } else if key == blt.TK_RIGHT {  
            player.move(1, 0)  
        } else {  
            return didntTakeTurn  
        }  
    }  
    return takeTurn  
}  
```

At start, we are checking for events should close application, then we are handling all other player input; if it is valid, handleKeys returns "take-turn", if not - "didnt-take-turn".

It's necessary to update main loop as well: we'll clear objects only if gameState is "playing" or player made valid move. Also we won't need checking for `TK_CLOSE` and `TK_ESCAPE` anymore - we can remove whole conditional, including `handleKeys(key)`. Instead, playerAction will read string from handleKeys, and if playerAction will contain "exit", it'll break the loop.

[Code for part 5 - game states](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/05c/main.go)

## Fighting orderly  
`first draft`  
Next step is about turns order and player making an attack. To keep things simple, player will take turn first as `handleKeys()` action, then monsters will take own turns.

After handling player action in main loop of the game, iterate through `objects` slice and print angry growling - it's simple debug-like message, to make sure that things works properly.

```go  
func loopOver() {  
(...)  
        playerAction = hadnleKeys(key)  
        if playerAction == exit {  
            break  
        }  
        if gameState == playing && playerAction != didntTakeTurn {  
            for i := 0; i < len(objects); i++ {  
                n := objects[i]  
                if n != player {  
                    fmt.Println("The", n.name, "growls!")  
                }  
            }  
        }  
(...)  
```

Remember to add `fmt` to imports for `Println` use.

We won't call `player.move` directly inside `handleKeys` anymore. Instead, we are going to use new function, `playerMoveOrAttack`:

```go  
func playerMoveOrAttack(dx, dy int) {  
    /* Function playerMoveOrAttack checks cell that
       player intend to cross for presence of monsters;
       if monster is present, prints debug message;
       else moves player.*/ 
    x := player.x + dx  
    y := player.y + dy  
    var target *Object  
    for i := 0; i < len(objects); i++ {  
        obj := objects[i]  
        if obj.x == x && obj.y == y {  
            target = obj  
            break  
        }  
    }  
    if target == nil {  
        player.move(dx, dy)  
    } else {  
        fmt.Println("The", target.name, "laughts at your puny efforts to attack him!")  
    }  
}  
```

As usual, code is a bit verbose, but really easy to understand: game checks if map cell that player intend to cross is occupied by monster; if is - print debug message; if isn't - moves player into that tile.

TODO: update comments; maybe could I handle 'gameState' in the same way as 'playerAction'?