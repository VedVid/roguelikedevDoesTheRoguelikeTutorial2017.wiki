# Part 3 - The dungeon

## Dungeon building blocks  
`second draft`  
It's time to make proper dungeon generator instead of an empty map.

We'll start with new `Rect` struct that will help us to create rooms.

```go  
type Rect struct {  
    x, y int  
    w, h int  
}  
```

Now we can specify room data: its size and place on map by using `x` and `y` as start coordinates, and given `w`idth and `h`eight. We'll use it with new `createRoom(room Rect)` function:  

```go  
func createRoom(room Rect) {  
    /* Function createRoom uses Rect struct for
       marking specific area as passable;
       takes initial [x][y]cell and width, height of room,
       then iterates through map.*/
    for x := room.x + 1; x < room.x+room.w; x++ {  
        for y := room.y + 1; y < room.y+room.h; y++ {  
            board[x][y].blocked = false  
            board[x][y].blocksSight = false  
        }  
    }  
}  
```

Creating rooms is not enough to make proper dungeon generator - at least in our case. We need to connect rooms by the tunnels. But first, we'll write two small auxiliary functions that will return bigger and smaller value of two integers. Unfortunately, Go's standard library doesn't have such a functions built-in.

```go  
func min(a, b int) int {  
    /* Function min returns smaller of two integers.*/  
    if a < b {  
        return a  
    }  
    return b  
}  
  
func max(a, b int) int {  
    /* Function max returns bigger of two integers.*/  
    if a > b {  
        return a  
    }  
    return b  
}  
```

Now, we can start to work on tunneling:  

```go  
func horizontalTunnel(x1, x2, y int) {  
    /* Function horizontalTunnel carves passable area  
       from x1 to x2 on y row.*/  
    for x := min(x1, x2); x < max(x1, x2)+1; x++ {  
        board[x][y].blocked = false  
        board[x][y].blocksSight = false  
    }  
}  
    
func verticalTunnel(y1, y2, x int) {  
    /* Function verticalTunnel carves passable area  
       from y1 to y2 on x column.*/  
    for y := min(y1, y2); y < max(y1, y2)+1; y++ {  
        board[x][y].blocked = false  
        board[x][y].blocksSight = false  
    }  
}  
```

For testing our new functions, we need to modify `makeMap` function. All map cells should start blocked; we'll use `createRoom` to makes two rectangular areas of passable tiles, then horizontalTunnel to connect them:

```go  
func makeMap() {  
    /* Function makeMap creates dungeon map by
       creating empty 2d array then filling it by Tiles.
       Rooms, corridors and objects are placed manually.*/ 
    newMap := make([][]*Tile, mapSizeX)  
    for i := range newMap {  
        newMap[i] = make([]*Tile, mapSizeY)  
    }  
    for x := 0; x < mapSizeX; x++ {  
        for y := 0; y < mapSizeY; y++ {  
            newMap[x][y] = &Tile{true, true}  
        }  
    }  
    board = newMap  
    room1 := Rect{20, 15, 10, 15}  
    room2 := Rect{50, 15, 10, 15}  
    createRoom(room1)  
    createRoom(room2)  
    horizontalTunnel(25, 55, 23)  
    player.x = 25  
    player.y = 23  
}  
```  

[Code for part 3 - dungeon building blocks](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/03a/main.go)

## Dungeon generator  
`second draft`  
Procedurally generation of maps is probably the most important feature of the roguelikes, so we are going to create true dungeon generator. Roguebasin tutorial's principles are simple: create some rooms, make it sure that they are not overlapping, then connect them by tunnels.

At start, we need to write two auxiliary methods: `center` for getting coordinates of room's center, and `intersect` for overlapping check:

```go  
func (room *Rect) center() (cx, cy int) {  
    /* center is method that gets center cell of room.*/ 
    centerX := (room.x + (room.x + room.h)) / 2  
    centerY := (room.y + (room.y + room.w)) / 2  
    return centerX, centerY  
}  
  
func (room *Rect) intersect(other *Rect) bool {  
    /* intersect is method that checks by coordinates comparison
       if rooms (room and other) are not overlapping;
       returns true or false.*/  
    cond1 := (room.x <= other.x+other.w)  
    cond2 := (room.x+room.w >= other.x)  
    cond3 := (room.y <= other.y+other.h)  
    cond4 := (room.y+room.h >= other.y)  
    return (cond1 && cond2 && cond3 && cond4)  
}  
```

It's simple enough: `center` gets middle cell of the room by division room height and width; `intersect` checks for overlapping by comparing rooms coordinates and size.

Our generator needs to basic data to operate, like size and number of rooms. So, we'll provide it as constants:

```go  
roomMaxSize = 10  
roomMinSize = 6  
maxRooms    = 30  
```

Finally, we can start to code map generator. At start, remove old, useless code (hardcoded rooms, tunnel, and player location). After modifications I'll describe later, whole makeMap function should looks like this:

```go  
func makeMap() {  
    /* Function makeMap creates dungeon map by:
       - creating empty 2d array then filling it by Tiles;
       - creating new room that doesn't overlap other rooms;
       - connects rooms using tunnels.*/
    var rooms []*Rect  
    newMap := make([][]*Tile, mapSizeX)  
    for i := range newMap {  
        newMap[i] = make([]*Tile, mapSizeY)  
    }  
    for x := 0; x < mapSizeX; x++ {  
        for y := 0; y < mapSizeY; y++ {  
            newMap[x][y] = &Tile{true, true}  
        }  
    }  
    board = newMap  
    numRooms := 0  
    for i := 0; i < maxRooms; i++ {  
        w := rand.Intn(roomMaxSize-roomMinSize) + roomMinSize  
        h := rand.Intn(roomMaxSize-roomMinSize) + roomMinSize  
        x := rand.Intn(mapSizeX - w - 1)  
        y := rand.Intn(mapSizeY - h - 1)  
        newRoom := &Rect{x, y, w, h}  
        failed := false  
        for j := 0; j < len(rooms); j++ {  
            otherRoom := rooms[j]  
            if newRoom.intersect(otherRoom) == true {  
                failed = true  
                break  
            }  
        }  
        if failed == false {  
            createRoom(newRoom)  
            newX, newY := newRoom.center()  
            if numRooms == 0 {  
                player.x = newX  
                player.y = newY  
            } else {  
                prevX, prevY := rooms[numRooms-1].center()  
                if rand.Intn(1+1) == 1 {  
                    horizontalTunnel(prevX, newX, prevY)  
                    verticalTunnel(prevY, newY, newX)  
                } else {  
                    verticalTunnel(prevY, newY, prevX)  
                    horizontalTunnel(prevX, newX, newY)  
                }  
            }  
            rooms = append(rooms, newRoom)  
            numRooms++  
        }  
    }  
}  
```

Basic algorithm is rather simple, but a bit verbose. We set room width and height (random value between maximal and minimal size), and starting `x` and `y` (random coordinates that won't cross dungeon borders). Random integer generation from Go standard library is a bit clunky - rand.Intn takes only one argument, then returns [0, n) (value between 0 and argument-1). If we need to get random integer withing range, we need to use small workaround: get random int of (maxValue-minValue), then add minValue to received result.  
But it looks a bit messy, so you can write helper function `randIntRange`:

```go  
func randIntRange(a, b int) int {  
    /* Function randIntRange returns random integer withing specified range;
       uses rand.Intn(n) from standard library that returns [0, n).*/ 
    return rand.Intn(b-a) + a  
}  
```

Then change `w` and `h` to `randIntRange(roomMinSize, roomMaxSize)`.  
`newRoom` is *designed* by `&Rect{x, y, w, h}`. Next, we are looping through rooms slice and checking if new room doesn't overlap existing ones. If not, use `createRoom` with `newRoom`, then get its center coordinates as `newX` and `newY` - we will need them later. If it is first room of new map, put player on the center of that room.  
If not, we need to use tunneling functions to connect new room to existing dungeon. We need to start with getting center of previously created room by `prevX, prevY := rooms[numRooms-1].center()`. Sometimes it's impossible to connect two rooms by single horizontal or vertical tunnel. In that case, it's necessary to use two tunnels - one vertical and one horizontal. We use *coin flip* to decide if generator will start carving vertical or horizontal tunnel. Why I coded it as rand.Intn(1+1)? As I wrote earlier, maximal value that rand.Intn(n) returns is n-1. So, if we need to flip coin (so get values 0 or 1) we need to declare 2 instead of 1 as Intn argument. But *for me* it's easier to remember about that issue by use `+1` rather to by passing incremented value.  
For example, `verticalTunnel` gets old room center as starting point, then carves passable area to the center X of new room.  
At the end of loop, our new valid room is added to the rooms slice, and the number of rooms increases.

### Double returns  
`second draft`  
Roguebasin tutorial use tuples for `newXY` and `prevXY`. Method `center` needs to provide two values, but in most languages, including python, it is not possible to return more than one value; as *workaround* we could put some values into data structure - list, tuple, set, etc. Go let us to use double returns, without type restrictions. You will need to assign two variables to call such a function properly, but as usual you can skip unwanted variable declaration by `_`. 

```go  
func returnMultiple() (string, int) {  
    return "abc", 321  
}  
  
a, b := returnMultiple()  
onlyString, _ := returnMultiple()  
_, onlyInt := returnMultiple()  
```

[Code for part 3 - dungeon generator](https://github.com/VedVid/roguelikedev-does-the-complete-roguelike-tutorial/blob/master/tutorial/03b/main.go)