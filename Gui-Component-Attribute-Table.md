# Info
Im currently making a GUI Framework and I want it to be able to interface with MAAL/MAAB.

For that I need to be able to access components of the GUI and manipulate them.

Since every Component can have different attributes, I will document tables for the base stuff and for each special component.

Send help 💀


## Tables

### Base Component Attributes
| Attribute Number | Attribute Name  | Datatype |
|------------------|-----------------|----------|
| 10               | Position X      | INT32    |
| 11               | Position Y      | INT32    |
| 20               | Size Fixed X    | INT32    |
| 21               | Size Fixed Y    | INT32    |
| 22               | Size Scaled X   | DOUBLE   |
| 23               | Size Scaled Y   | DOUBLE   |
| 24               | Size Is X Fixed | BOOL     |
| 25               | Size Is Y Fixed | BOOL     |
| 30               | Actual Size X   | INT32    |
| 31               | Actual Size Y   | INT32    |
| 40               | ID              | INT64    |
| 41               | Parent ID       | INT64    |
| 42               | Is Hidden       | BOOL     |


### Box Component
| Attribute Number | Attribute Name | Datatype |
|------------------|----------------|----------|
| 10               | BG Color       | UINT32   |

### Button Component
| Attribute Number | Attribute Name                  | Datatype |
|------------------|---------------------------------|----------|
| 10               | Text Color Default              | UINT32   |
| 11               | Text Color Hover                | UINT32   |
| 12               | Text Color Click                | UINT32   |
| 20               | Background Color Default        | UINT32   |
| 21               | Background Color Hover          | UINT32   |
| 22               | Background Color Click          | UINT32   |
| 30               | Stick To Default Colors         | BOOL     |
| 31               | Mouse Hovering Over Button      | BOOL     |
| 32               | Mouse Clicking On Button        | BOOL     |
| 40               | Internal Box Component ID       | INT64    |
| 41               | Internal Rectangle Component ID | INT64    |
| 42               | Internal Text Component ID      | INT64    |

### Rectangle Component
| Attribute Number | Attribute Name | Datatype |
|------------------|----------------|----------|
| 10               | Fill Color     | UINT32   |

### Text Component
| Attribute Number | Attribute Name   | Datatype |
|------------------|------------------|----------|
| 10               | Text Color       | UINT32   |
| 11               | Background Color | UINT32   |
| 20               | Text Address     | UINT64   |
| 30               | Center Text      | BOOL     |
| 31               | Use Fixed Size   | BOOL     |

### TextField Component
| Attribute Number | Attribute Name                  | Datatype |
|------------------|---------------------------------|----------|
| 10               | Text Color                      | UINT32   |
| 11               | Background Color                | UINT32   |
| 21               | Mouse Hovering Over Button      | BOOL     |
| 22               | Mouse Clicking On Button        | BOOL     |
| 30               | Internal Box Component ID       | INT64    |
| 31               | Internal Rectangle Component ID | INT64    |
| 32               | Internal Text Component ID      | INT64    |

### Screen Component
| Attribute Number | Attribute Name        | Datatype |
|------------------|-----------------------|----------|
| 10               | Window ID             | INT64    |
| 11               | Background Color      | UINT32   |
| 12               | Selected Component ID | INT64    |



