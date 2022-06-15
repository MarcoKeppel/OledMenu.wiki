# Class `Menu`

## Member variables

-   ```c++
    OledMenu *oledMenu
    ```

    Pointer to the `OledMenu` instance this menu wil be part of

-   ```c++
    int id
    ```

    Unique ID of the menu. In practice this is not used in this library as of now.

-   ```c++
    const char *name
    ```

    Name of the menu (human-readeable). This is not used by the library, but it can be used, for example, by the developer to print the name of the menu on the screen (inside the `drawFunction(Menu*)` of the menu).

-   ```c++
    void (*drawFunction)(Menu *m)`
    ```

    Pointer to the function to be used to draw the menu on the screen. This function should be written by the developer, and a pointer to it should be passed as a parameter to the constructor of this class when creating a new menu.

    `TODO` provide some standardised, ready to go, functions

-   ```c++
    void (*handleClick)(Menu *m, int btnMillis)
    ```

    Pointer to the function to be used to handle button clicks on this menu. This function should be written by the developer, and a pointer to it should be passed as a parameter to the constructor of this class when creating a new menu.

    `TODO` provide some standardised, ready to go, functions

## Member methods

-   ```c++
    Menu::Menu(OledMenu *oledMenu, int id, char *name, int nPage, void(*drawFunction)(Menu *m))
    ```

    Calls `Menu::Menu(oledMenu, id, name, nPage, drawFunction, nullptr)`

-   ```c++
    Menu::Menu(OledMenu *oledMenu, int id, char *name, int nPage, void(*drawFunction)(Menu *m), void(*handleClick)(Menu *m, int btnMillis))`
    ```


    Parameters:
    - `OledMenu *oledMenu`: pointer to the `OledMenu` instance this menu wil be part of

    Initializes the `Menu` object, by setting the necessary class members according to the parameters provided.

    `TODO` move this to the `void OledMenu::addMenu(Menu *m)` method
