# Room

Rooms are Grids of Tiles. There are many different kinds of rooms, and they can be constructed in many different configurations.

## Passages

Passages are a specific kind of room. There are a finite number of passages, each with their own unique set of configurations available to them. Passages are used as connectors between other rooms in dungeons.

### Passage 1
Continue straight 30ft. No doors or side passages.

#### Basic Shapes

```
# # # # # #
# # # # # #
           
           
# # # # # #
# # # # # #
```
or
```
# # # # # #
# # # # # #
           
# # # # # #
# # # # # #
```
or
```
# #     # #
# #     # #
# #     # #
# #     # #
# #     # #
# #     # #
```
or
```
# #   # #
# #   # #
# #   # #
# #   # #
# #   # #
# #   # #
```

### Passage 2
Continue straight 20ft. Door to the right, then an additional 10ft ahead.

#### Basic Shape

```
# # # # # # #
# # # # # # #

# # # # d # #
# # # #   # #
```
or
```
# # # # # # #
# # # # # # #


# # # # d # #
# # # #   # #
```
or
```
# #   # #
# #   # #
# #   d  
# #   # #
# #   # #
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
# #     d  
# #     # #
# #     # #
# #     # #
# #     # #
```
or
```
# #   # #
# #   # #
# #   # #
# #   # #
  d   # #
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
# #     # #
# #     # #
  d     # #
# #     # #
# #     # #
```
or
```
# #   # # # #
# # d # # # #

# # # # # # #
# # # # # # #
```
or
```
# #   # # # #
# # d # # # #


# # # # # # #
# # # # # # #
```

### Passage 3
Continue straight 20ft. Door to the left, then an additional 10ft ahead.

#### Basic Shape
```
# # # #   # #
# # # # d # #

# # # # # # #
# # # # # # #
```
or
```
# # # #   # #
# # # # d # #


# # # # # # #
# # # # # # #
```
or
```
# #   # #
# #   # #
  d   # #
# #   # #
# #   # #
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
  d     # #
# #     # #
# #     # #
# #     # #
# #     # #
```
or
```
# #   # #
# #   # #
# #   # #
# #   # #
# #   d  
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
# #     # #
# #     # #
# #     d  
# #     # #
# #     # #
```
or
```
# # # # # # #
# # # # # # #

# # d # # # #
# #   # # # #
```
or
```
# # # # # # #
# # # # # # #


# # d # # # #
# #   # # # #
```

### Passage 4
Continue straight 20ft. Passage ends in a door.

#### Basic Shape
```
# # # # # #
# # # # # #
        d  
        d  
# # # # # #
# # # # # #
```
or
```
# # # # # #
# # # # # #
        d  
# # # # # #
# # # # # #
```
or
```
# #     # #
# # d d # #
# #     # #
# #     # #
# #     # #
# #     # #
```
or
```
# #   # #
# # d # #
# #   # #
# #   # #
# #   # #
# #   # #
```
or
```
# # # # # #
# # # # # #
  d        
  d        
# # # # # #
# # # # # #
```
or
```
# # # # # #
# # # # # #
  d        
# # # # # #
# # # # # #
```
or
```
# #     # #
# #     # #
# #     # #
# #     # #
# # d d # #
# #     # #
```
or
```
# #   # #
# #   # #
# #   # #
# #   # #
# # d # #
# #   # #
```

### Passage 5
Continue straight 20ft, side passage to the right, then an additional 10ft ahead.

#### Basic Shape
```
# #   # # # #
# #   # # # #

# # # # # # #
# # # # # # #
```
or
```
# #   # # # #
# #   # # # #


# # # # # # #
# # # # # # #
```
or
```
# #     # # # #
# #     # # # #

# # # # # # # #
# # # # # # # #
```
or
```
# #     # # # #
# #     # # # #


# # # # # # # #
# # # # # # # #
```
or
```
# #   # #
# #   # #
# #      
# #   # #
# #   # #
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
# #        
# #     # #
# #     # #
# #     # #
# #     # #
```
or
```
# #   # #
# #   # #
# #      
# #      
# #   # #
# #   # #
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
# #        
# #        
# #     # #
# #     # #
# #     # #
# #     # #
```
or
```
# #   # #
# #   # #
# #   # #
# #   # #
      # #
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
# #     # #
# #     # #
        # #
# #     # #
# #     # #
```
or
```
# #   # #
# #   # #
# #   # #
# #   # #
      # #
      # #
# #   # #
# #   # #
```
or
```
# #     # #
# #     # #
# #     # #
# #     # #
        # #
        # #
# #     # #
# #     # #
```
or
```
# # # # # # #
# # # # # # #

# # # #   # #
# # # #   # #
```
or
```
# # # # # # #
# # # # # # #


# # # #   # #
# # # #   # #
```
or
```
# # # # # # # #
# # # # # # # #

# # # #     # #
# # # #     # #
```
or
```
# # # # # # # #
# # # # # # # #


# # # #     # #
# # # #     # #
```

### Passage 6
Continue straight 20ft, side passage to the left, then an additional 10ft ahead.

#### Basic Shape

### Passage 7
Continue straight 20ft, comes to a dead end, and 10% chance of a secret door.

#### Basic Shape

### Passage 8
Continue straight 20ft, then the passage turns left and continues 10ft.

#### Basic Shape

### Passage 9
Continue straight 20ft, then the passage turns right and continues 10ft.

#### Basic Shape

## Starting Areas

Starting areas are a specific kind of room. There are a finite number of starting areas, each with their own unique set of configurations available to them. Starting Areas are used as the entrances to dungeons.

### Starting Area 1
Four passages will be added, one extending out in each cardinal direction from the room. Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

#### Base Shape
```
# # # # # # # #
# # # # # # # #
# #         # #
# #         # #
# #         # #
# #         # #
# # # # # # # #
# # # # # # # #
```

#### Example Shape
```
# #     # # # #
# #     # # # #
# #         # #
                   
            # #
# #         # #
# # #   # # # #
# # #   # # # #
```

### Starting Area 2
One passage will be added extending out in one cardinal direction from the room, chosen at random. Passages may be 5ft wide or 10ft wide and extend 10ft from the room. Two doors will be added extending out in two different cardinal directions from the room, chosen at random. Doors and passages may not occupy the same walls.

#### Base Shape

```
# # # # # # # #
# # # # # # # #
# #         # #
# #         # #
# #         # #
# #         # #
# # # # # # # #
# # # # # # # #
```

#### Example Shape
```
# #     # # # #
# #     # # # #
# #         # #
# #         d  
# #         # #
# #         # #
# # # d # # # #
# # #   # # # #
```

### Starting Area 3
Three doors will be added extending out in three different cardinal directions from the room, chosen at random.

#### Base Shape
```
# # # # # # # # # # # #
# # # # # # # # # # # #
# #                 # #
# #                 # #
# #                 # #
# #                 # #
# #                 # #
# #                 # #
# #                 # #
# #                 # #
# # # # # # # # # # # #
# # # # # # # # # # # #
```

#### Example Shape
```
# # # # # #   # # # # #
# # # # # # d # # # # #
# #                 # #
# #                 # #
# #                 # #
# #                 # #
  d                 # #
# #                 # #
# #                 # #
# #                 # #
# # # # # # # # d # # #
# # # # # # # #   # # #
```

### Starting Area 4
Two passages will be added extending out in two cardinal directions from the room, one on each long wall. Two doors will be added extending out in two cardinal directions from the room, one on each short wall. Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

#### Base Shapes

```
# # # # # # # # # # # # # # # # # # # #
# # # # # # # # # # # # # # # # # # # #
# #                                 # #
# #   # #   # #   # #   # #   # #   # #
# #   # #   # #   # #   # #   # #   # #
# #                                 # #
# # # # # # # # # # # # # # # # # # # #
# # # # # # # # # # # # # # # # # # # #
```
or
```
# # # # # # # #
# # # # # # # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# # # # # # # #
# # # # # # # #
```

#### Example Shapes
```
# # # # # # # # # # # # # # # #     # #
# # # # # # # # # # # # # # # #     # #
# #                                 # #
  d   # #   # #   # #   # #   # #   # #
# #   # #   # #   # #   # #   # #   # #
# #                                 d  
# # # # # # # # #   # # # # # # # # # #
# # # # # # # # #   # # # # # # # # # #
```
or
```
# # # #   # # #
# # # # d # # #
# #         # #
# #   # #      
# #   # #      
# #         # #
# #   # #   # #
      # #   # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# #   # #   # #
# #   # #   # #
# #         # #
# # # d # # # #
# # #   # # # #
```

### Starting Area 5
Four passages will be added extending out in each cardinal direction from the room, one on each wall. Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

#### Base Shape

```
# # # # # # # # # # # #
# # # # # # # # # # # #
# #                 # #
# #                 # #
# #                 # #
# #                 # #
# # # # # # # # # # # #
# # # # # # # # # # # #
```
or
```
# # # # # # # #
# # # # # # # #
# #         # #
# #         # #
# #         # #
# #         # #
# #         # #
# #         # #
# #         # #
# #         # #
# # # # # # # #
# # # # # # # #
```

#### Example Shape
```
# # # # #     # # # # #
# # # # #     # # # # #
# #                 
                    # #
                    # #
# #                 # #
# # # # # # # # #   # #
# # # # # # # # #   # #
```
or
```
# #   # # # # #
# #   # # # # #
# #         # #
# #         # #
# #            
# #            
# #         # #
            # #
            # #
# #         # #
# # # # #   # #
# # # # #   # #
```

### Starting Area 6
Four passages will be added, extending out in each cardinal direction from the room, one on each wall. Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

#### Base Shape

```
# # # # # # # #
# # # # # # # #
# # #     # # #
# #         # #
# #         # #
# # #     # # #
# # # # # # # #
# # # # # # # #
```

#### Example Shape
```
# # # #   # # #
# # # #   # # #
# # #     # # #
         
# #         
# # #     # # #
# # #     # # #
# # #     # # #
```

### Starting Area 7
Four passages will be added, extending out in each cardinal direction from the room, one on each wall. Passages may be 5ft wide or 10ft wide and extend 10ft from the room. One well (w) will be added to a Tile in the center of the room

#### Base Shape

```
# # # # # # # #
# # # # # # # #
# # #     # # #
# #         # #
# #         # #
# # #     # # #
# # # # # # # #
# # # # # # # #
```

#### Example Shape
```
# # # #   # # #
# # # #   # # #
# # #     # # #
      w  
# #         
# # #     # # #
# # #     # # #
# # #     # # #
```

### Starting Area 8
Door on 2 walls. Passage on 3rd wall. Secret door on 4th wall

#### Base Shape

```
# # # # # # # #
# # # # # # # #
# #         # #
# #         # #
# #         # #
# #         # #
# # # # # # # #
# # # # # # # #
```

#### Example Shape
```
# #     # # # #
# #     # # # #
# #         # #
# #         d      
# #         # #
# #         # #
# # # d # # # #
# # #   # # # #
```

### Starting Area 9

#### Base Shape
```
# #     # #
# #     # #
        # #
        # #
# #     # #
# #     # #
```
or
```
# #     # #
# #     # #
# #        
# #        
# #     # #
# #     # #
```
or
```
# # # # # #
# # # # # #
           
           
# #     # #
# #     # #
```
or
```
# #     # #
# #     # #
            
            
# # # # # #
# # # # # #
```

### Starting Area 10

#### Base Shape
```
# #     # #
# #     # #
           
           
# #     # #
# #     # #
```