# Grid
A Grid is a 1-dimensional vector of Nodes, which may be Rooms or Tiles. It constructs a new Grid structure with the given Node vector and number of columns.

### Fields
* `columns: usize` - The number of columns in the grid. Used to determine the number and length of columns and rows.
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

### Display

The Display function tells std::fmt how to display a grid on the screen. For each Tile in the grid, the Display function is called.

```
impl fmt::Display for Grid {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        for (i, node) in self.nodes.iter().enumerate() {
            if (i) % self.columns == 0 {
                write!(f, "{}", "\n")?;
            }
            write!(f, "{}", node)?;
        }
        write!(f, "{}\n----------", "")
    }
}
```

## enum Node
An enum specifying whether a Grid node is to be a Room or a Tile.

### Variants
* `Room(Grid)` - The Room variant has an associated Grid structure. This is used to specify which room is being described.
* `Tile(Tile)` - The Tile variant has an associated Tile structure. This is used to specify which tile is being described.

### Display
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