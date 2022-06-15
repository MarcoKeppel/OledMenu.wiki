# Class `OledMenu`

## Member variables

## Member methods

-   ```c++
    void OledMenu::init(Adafruit_SSD1306 *display)
    ```
    
    Parameters:
    - `Adafruit_SSD1306 *display`: an instance of `Adafruit_SSD1306` class
    
    Adds `display` object as class memmber `Adafruit_SSD1306 *display`.
    Initializes internal parameters.

    `TODO` this should be a constructor instead.

-   ```c++
    void OledMenu::addMenu(Menu *m)
    ```

    Parameters:
    - `Menu *m`: `Menu` object to be added (also subclasses of `Menu`)

    Add a `Menu` object to the list of menus. Menu is also a base class for other, "more specific", menu types.
    
    The order in which menus are added is important, as it will be the same order menus will be navigated when `void OledMenu::changeMenu()` is called.

-   ```c++
    void OledMenu::changeMenu()`
    ```

    Changes menu, (goes forward by one), wrapping around if the current menu is the last one.

    For example, this method could be called in the `handleClick(int)` function of the `Menu` object when a button press is performed.

    Calls `OledMenu::handleMenu()` before returning.

-   ```c++
    void OledMenu::handleMenu()
    ```

    Clears the screen and draws the current menu by calling its associated draw function ( `void (*drawFunction)(Menu *m)` ).

-   ```c++
    void OledMenu::handleClick(int btnMillis)`
    ```

    Parameters:
    - `int bntMillis`: number of milliseconds the button was pressed
    
    Handles the event of a user pressing the button. It does not handle the detection of the button being pressed/released, that has to be handled by the developer.

    Calls the handle click function (referenced by the function pointer `void (*handleClick)(Menu *m, int btnMillis)`, member of the `Menu` class) of the current menu.
