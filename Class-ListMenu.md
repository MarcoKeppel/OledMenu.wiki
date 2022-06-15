# Class `ListMenu : Menu`

This class inherits from `Menu`

## Member variables

-   ```c++
    bool isEditing;
    ```

    `true` if the `ListMenu` instance is in editing mode (to modify the value of an option), `false` otherwise. Edit mode can be entered or exited via the `enterEditOption(bool)` method.

    `TODO` make it private and provide a getter method

-   ```c++
    int currentOption
    ```

    Currently selected option.

    Can be changed via the `changeOption()` method.
    
    For example, it can be used to know which line to highlight when drawing the menu on the display.

    `TODO` make it private and provide a getter method

-   ```c++
    int nOption
    ```

    Total number of options present. Defaults to `0`.

    `TODO` make it private and provide a getter method

## Member methods

-   ```c++
    ListMenu::ListMenu(OledMenu *oledMenu, int id, char *name, int nPage, void(*drawFunction)(Menu *m))
    ```

    Calls `ListMenu::ListMenu(oledMenu, id, name, nPage, drawFunction, nullptr)`

-   ```c++
    ListMenu::ListMenu(OledMenu *oledMenu, int id, char *name, int nPage, void(*drawFunction)(Menu *m), void(*handleClick)(Menu *m, int btnMillis))
    ```


    Parameters:
    - `OledMenu *oledMenu`: pointer to the `OledMenu` instance this menu will be part of
    - `TODO`

    Calls `Menu::Menu(oledMenu, id, name, nPage, drawFunction, handleClick)`

    Initializes the `ListMenu` object, by setting the necessary class members according to their initial values.
