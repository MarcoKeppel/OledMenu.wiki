```c++
class OledMenu
```

This is the main class of this library.

It contains all the menus, keeps track of the state, transitions between different menus, handles all events from and to the outside.

```c++
class Menu
```

This is the base class for all types of menu. By itself it's a simple menu with an ID, a name, a draw function, and a button click handler.

All other menus inherit from this class, either directly or indirectly.

The click handler and draw functions are called by the `OledMenu` class, which gets che current menu and calls the respective functions via their function pointer (class member variable).

```c++
class ListMenu : public Menu
```

`TODO`

```c++
class ListMenu : public Menu
```

This class inherits from `Menu`.

It is specifically designed to handle a list of (integer) parameters, and give the user a way to select and edit them.
Every parameter is composed of a `char*` and `int*`, and can be added by calling the `addOption(char*, int*)` method.

Events to select, increase/decrease, and deselect parameters can be defined in the click handler passed to the `ListMenu` object via the constructor. Simply call the respective methods in the click handler.
