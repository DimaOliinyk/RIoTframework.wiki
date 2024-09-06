# **Approximate GUI of a project**
### **Main window**
* Navigation bar (top, exit to list of files, name, settings, run/stop)
* UI elements (button (on/off), analog value display, graph)

![Новий проєкт (1)](https://github.com/user-attachments/assets/9ad9f5f4-c236-4c94-bea1-5373b3358e44)


### **Crud popup menus**

- Adding tiles elements with a list of available items
- Displaying properties of existing tile with ability to change and save them or deleting

![Новий проєкт(2)](https://github.com/user-attachments/assets/4384dd2c-1836-4aeb-bcf8-27e5d69079b6)

# **Classes and their behaviour**

### **List of classses**
1) **Tile** - an abstract UI element which supports CRUD operations and enables 

   1.1) control over an IoT device 

   1.2) or receive and visualize data 

2) **Grid** - responsable for monitoring available space for dynamic UI elements (by storing every UI element position) and checks for overlaping

3) **Interpreter** - encodes signals sent to and decodes signals received from an IoT device **also** fowards data 

4) **Tile Factory** - creates specified **Tile** and adds to the grid

### **Tiles hierarchy**

![Діаграма без назви](https://github.com/user-attachments/assets/782aa11b-74aa-4e97-a1a7-fa9be20fbfef)

- Private variable **position** saves current Tile position on canvas
- Public property **Name** saves name of the Tile which will be displayed on the top-left corner of the Tile
- Private list **components** saves all UI elements used for creating a Tile wich will be a composition of the latter.
- Private variable **dimentions** stores the dimentions (in number of occupied tiles) of the Tile


### **Tile CRUD operations**

![Діаграма без назви2 drawio](https://github.com/user-attachments/assets/515534ff-2c01-472d-89cd-6f760615a71f)

Tiles are created with factory class which passes coordinates to tile's constructor.
Factory will construct the specified class derived from the abstract Tile. 
