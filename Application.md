# **Approximate view of a project**
* Navigation bar (top, exit to list of files, name, settings, run/stop)
* UI elements (button (on/off), analog value display, graph)

![Новий проєкт (1)](https://github.com/user-attachments/assets/9ad9f5f4-c236-4c94-bea1-5373b3358e44)

# **Dynamic UI element creation in detail**

![Діаграма без назви](https://github.com/user-attachments/assets/782aa11b-74aa-4e97-a1a7-fa9be20fbfef)

- Private variable **position** saves current Tile position on canvas
- Public property **Name** saves name of the Tile which will be displayed on the top-left corner of the Tile
- Private list **components** saves all UI elements used for creating a Tile wich will be a composition of the latter.
- Private variable **dimentions** stores the dimentions (in number of occupied tiles) of the Tile


# **Tile CRUD operations**

![Діаграма без назви2 drawio](https://github.com/user-attachments/assets/515534ff-2c01-472d-89cd-6f760615a71f)

Tiles are created with factory class which passes coordinates to tile's constructor.
Factory will construct the specified class derived from the abstract Tile. 
