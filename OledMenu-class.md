## Class methods

- ### `void OledMenu::init(Adafruit_SSD1306 *display)`

    - `Adafruit_SSD1306 *display`: an instance of `Adafruit_SSD1306` class

    Adds `display` object as class memmber `Adafruit_SSD1306 *display`.
    Initializes internal parameters.

    `TODO` this should be a constructor instead.

- ### `void OledMenu::addMenu(Menu *m)`

    - `Menu *m`: `Menu` object to be added (also subclasses of `Menu`)

    Add a `Menu` object to the list of menus. Menu is also a base class for other, "more specific", menu types.
    
    The order in which menus are added is important, as it will be the same order menus will be navigated when `void OledMenu::changeMenu()` is called.

- ### `void OledMenu::changeMenu()`

    Changes menu, (goes forward by one), wrapping around if the current menu is the last one.

    Calls `OledMenu::handleMenu()` before returning.

- ### `void OledMenu::handleMenu()`

    Clears the screen and draws the current menu by calling its associated draw function ( `void (*drawFunction)(Menu *m)` ).

- ### `void OledMenu::handleClick(int btnMillis)`

    - `int bntMillis`: number of milliseconds the button was pressed
    
    Calls the handle click function ( `void (*handleClick)(Menu *m, int btnMillis)` ) of the current menu.
