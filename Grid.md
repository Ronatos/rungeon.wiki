# grid::Grid
A Grid is a 1-dimensional vector of Nodes, which may be Rooms or Tiles. It constructs a new Grid structure with the given Node vector and number of columns.

### Fields
* `columns: usize` - The number of columns in the Grid. Used to determine the number and length of columns and rows. Note that there is no 0th column. For example: a Grid with 1 column and a vector length of 3 has 3 rows of 1 value each. Vector indexing is handled internally.
* `nodes: Vec<Node>` - A vector of Nodes, which makes up the grid. Nodes may either hold a Room or a Tile.

### Panics
* The length of the Node vector must be divisible by the number of columns.

### Examples
#### Example 1
```
Grid {
    columns: 3,
    nodes: vec![
        Node::Tile(Tile {icon: "a"}), // Column 1
        Node::Tile(Tile {icon: "b"}), // Column 2
        Node::Tile(Tile {icon: "c"}), // Column 3
        Node::Tile(Tile {icon: "d"}), // Column 1
        Node::Tile(Tile {icon: "e"}), // Column 2
        Node::Tile(Tile {icon: "f"}), // Column 3
        Node::Tile(Tile {icon: "g"}), // Column 1
        Node::Tile(Tile {icon: "h"}), // Column 2
        Node::Tile(Tile {icon: "i"}), // Column 3
    ]
}
``` 
```
Output:

a b c
d e f
g h i
```

### grid::Grid::Display()

The Display function tells std::fmt how to display a Grid on the screen. For each Tile in the Grid, the Display function is called. A Grid is displayed in the following order:

```
01 02 03
04 05 06
07 08 09
```

## grid::Grid::Node
An enum specifying whether a Grid Node is to be a Room or a Tile.

### Variants
* `Room(Grid)` - The Room variant has an associated Grid structure. This is used to specify which room is being described.
* `Tile(Tile)` - The Tile variant has an associated Tile structure. This is used to specify which tile is being described.

### grid::Grid::Node::Display()
The Display function tells std::fmt how to display a node on the screen. Nodes must be "displayable" because the Grid Display method relies on displaying nodes.

```
impl fmt::Display for Node {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Node::Room(grid) => write!(f, "{}", grid),
            Node::Tile(tile) => write!(f, "{}", tile)
        }
    }
}
```
# grid::tile::Tile
A Tile is defined as a static part of the environment, and has the ability to exist "underneath" interactable objects such as a table, pile of gold, or a goblin. The floors and walls are examples of Tiles. The Tile's icon is printed if nothing is occupying it.

### Fields
* `kind: TileKind` - The Tile's true identity, despite what it looks like. The TileKind field is an enum because there are a limited number of Tile types, and to allow performant comparisons.
* `icon: TileIcon` - What is to be displayed when the Tile is unoccupied. The Icon field is an enum because there are a limited number of icons that may be displayed, and they should be consistent in their meaning. The icon is not dependent upon the `kind` field, however. This is to allow cases such as secret doors.

### Examples
#### Example 1

```
pub struct Tile {
    kind: TileKind::Wall,
    icon: TileIcon::Wall
}
```
### grid::tile::Tile::Display

The Display function tells std::fmt how to display a Tile on the screen. Tiles must be "displayable" because the Grid Display methods rely on displaying Tiles. Tile icons are displayed.

```
impl fmt::Display for Tile {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.icon)
    }
}
```

## grid::tile::Tile::TileKind
An enum specifying what kind of Tile is being referenced. This is considered the true nature of the Tile, despite what it may appear to be.

## grid::tile::Tile::TileIcon
An enum specifying the type of icon that should be displayed when a Tile is displayed. This is what is displayed on the screen, despite what it may actually be.

### grid::tile::Tile::TileIcon::Display
The Display function tells std::fmt how to display a Tile on the screen. This is where the TileIcon variant is decoded to reveal what the icon actually looks like.

```
impl fmt::Display for TileIcon {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            TileIcon::Door => write!(f, "{} ", "d"),
            TileIcon::Floor => write!(f, "{} ", " "),
            TileIcon::Wall => write!(f, "{} ", "#"),
            TileIcon::Well => write!(f, "{} ", "w"),
        }
    }
}
```