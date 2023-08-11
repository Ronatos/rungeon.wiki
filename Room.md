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

#### Basic Shape

#### Example Shape

### Passage 5

#### Basic Shape

#### Example Shape

### Passage 6

#### Basic Shape

#### Example Shape

### Passage 7

#### Basic Shape

#### Example Shape

### Passage 8

#### Basic Shape

#### Example Shape

### Passage 9

#### Basic Shape

#### Example Shape

## Starting Areas

Starting areas are a specific kind of room. There are a finite number of starting areas, each with their own unique set of configurations available to them. Starting Areas are used as the entrances to dungeons.

### Starting Area 1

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

#### Configurations

* Four passages will be added, one extending out in each cardinal direction from the room.
* Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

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

#### Configurations
* One passage will be added extending out in one cardinal direction from the room, chosen at random.
* Passages may be 5ft wide or 10ft wide and extend 10ft from the room.
* Two doors will be added extending out in two different cardinal directions from the room, chosen at random.
* Doors and passages may not occupy the same walls.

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

#### Configurations
* Three doors will be added extending out in three different cardinal directions from the room, chosen at random.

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

#### Configurations
* Two passages will be added extending out in two cardinal directions from the room, one on each long wall.
* Two doors will be added extending out in two cardinal directions from the room, one on each short wall.
* Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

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

#### Configurations
* Four passages will be added extending out in each cardinal direction from the room, one on each wall.
* Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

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

#### Configurations
* Four passages will be added, extending out in each cardinal direction from the room, one on each wall.
* Passages may be 5ft wide or 10ft wide and extend 10ft from the room.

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

#### Configurations
* Four passages will be added, extending out in each cardinal direction from the room, one on each wall.
* Passages may be 5ft wide or 10ft wide and extend 10ft from the room.
* One well (w) will be added to a Tile in the center of the room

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

#### Configurations
* Door on 2 walls
* Passage on 3rd wall
* Secret door on 4th wall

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