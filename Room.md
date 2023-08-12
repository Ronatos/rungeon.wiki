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